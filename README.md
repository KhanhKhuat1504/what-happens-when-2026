# What Happens When You Type google.com Into Your Browser and Press Enter?
*Updated for 2026 — HTTP/3, QUIC, Service Workers, modern TLS, and beyond*

---

> This document is an updated (2026) revision of [what-happens-when](https://github.com/alex/what-happens-when) by Alex Gaynor and contributors, originally licensed CC0. It has been substantially rewritten by [KhanhKhuat1504](https://github.com/KhanhKhuat1504) with the assistance of [Claude.ai](https://claude.ai) to reflect modern web standards including TLS 1.3, HTTP/3, QUIC, Service Workers, Early Hints, and more.

---

## Table of Contents

1. [The "g" Key is Pressed](#the-g-key-is-pressed)
2. [The "Enter" Key Bottoms Out](#the-enter-key-bottoms-out)
3. [Interrupt Fires (Non-USB Keyboards)](#interrupt-fires-not-for-usb-keyboards)
4. [OS-Level Key Handling](#os-level-key-handling)
5. [Parse URL](#parse-url)
6. [Is It a URL or a Search Term?](#is-it-a-url-or-a-search-term)
7. [Convert Non-ASCII Unicode Characters](#convert-non-ascii-unicode-characters-in-the-hostname)
8. [Check HSTS List](#check-hsts-list)
9. [Service Worker Intercept Check](#service-worker-intercept-check)
10. [DNS Lookup](#dns-lookup)
11. [ARP Process](#arp-process)
12. [Opening a Socket](#opening-of-a-socket)
13. [TLS 1.3 Handshake](#tls-13-handshake)
14. [HTTP Protocol: HTTP/1.1, HTTP/2, and HTTP/3](#http-protocol)
15. [QUIC and HTTP/3](#quic-and-http3)
16. [CORS and Preflight Requests](#cors-and-preflight-requests)
17. [HTTP Server Request Handling](#http-server-request-handle)
18. [CDN Edge Nodes](#cdn-edge-nodes)
19. [Behind the Scenes of the Browser](#behind-the-scenes-of-the-browser)
20. [HTML Parsing](#html-parsing)
21. [CSS Interpretation](#css-interpretation)
22. [JavaScript Execution and the Event Loop](#javascript-execution-and-the-event-loop)
23. [Page Rendering](#page-rendering)
24. [GPU Rendering](#gpu-rendering)
25. [Post-Rendering and User-Induced Execution](#post-rendering-and-user-induced-execution)

---

## The "g" Key is Pressed

When you press the "g" key, the browser receives the key event and its address bar auto-complete logic activates. Depending on the browser's algorithm, your browsing history, bookmarks, cookies, synced data across devices, and popular searches from the internet at large, a dropdown of suggestions appears below the URL bar. Most modern browsers also query their own suggestion APIs (e.g., Google's Suggest API, Bing's autosuggest) in near real-time. As you type "google.com", each keypress refines suggestions. The browser may predict "google.com" before you finish typing.

Modern browsers also perform **speculative preconnect**: as soon as a URL candidate is highly probable (e.g., you've typed "goo"), the browser may begin DNS resolution or even a TCP/TLS connection to the predicted host in the background, before you press Enter.

---

## The "Enter" Key Bottoms Out

When the Enter key physically bottoms out, an electrical circuit specific to the Enter key closes — either directly (mechanical switch) or capacitively (membrane keyboard). A small current flows into the keyboard's logic circuitry, which scans the state of each key switch, debounces the electrical noise from the rapid intermittent closure of the switch, and converts it to a keycode integer (13 for Enter).

### USB Keyboard

- The USB circuitry of the keyboard is powered by the 5V supply on pin 1 from the computer's USB host controller.
- The keycode is stored in an internal keyboard register called an "endpoint".
- The host USB controller polls the endpoint at an interval declared by the device (commonly 1–10ms). Standard HID keyboards use ~10ms; gaming keyboards and full-speed USB devices may poll as fast as 1ms or lower.
- The value passes to the USB SIE (Serial Interface Engine), which converts it into one or more USB packets following the low-level USB protocol.
- These packets are transmitted as a differential electrical signal over the D+ and D− pins at up to 1.5 Mb/s (HID devices are declared as "low-speed" devices under USB 2.0).
- The computer's host USB controller decodes the serial signal, and the HID universal keyboard device driver interprets it. The keycode is passed into the OS hardware abstraction layer.

### Touchscreen / Virtual Keyboard

- A finger on a capacitive touch screen completes an electrostatic circuit, creating a voltage drop at that point. The screen controller raises an interrupt with the coordinate.
- The mobile OS notifies the focused application of a press event on a GUI element (the virtual keyboard).
- The virtual keyboard raises a software interrupt sending a "key pressed" message to the OS.
- The OS notifies the focused application of the key pressed event.

---

## Interrupt Fires (Not for USB Keyboards)

For non-USB keyboards (legacy PS/2 or ADB), the keyboard sends a signal on its **IRQ (Interrupt Request Line)** — historically IRQ 1 for PS/2 keyboards — which is mapped to an interrupt vector (integer) by the interrupt controller. The CPU uses the Interrupt Descriptor Table (IDT) to map interrupt vectors to kernel-supplied interrupt handler functions. When the interrupt arrives, the CPU indexes the IDT and runs the handler, entering the kernel.

USB keyboards do not raise a hardware IRQ line directly. Instead, the **USB host controller** itself generates interrupts when USB transfer events complete (e.g., when it has retrieved data from the keyboard's endpoint during polling). The distinction is that it is the host controller — not the peripheral — that signals the CPU.

---

## OS-Level Key Handling

### Windows

The HID transport passes the key-down event to `KBDHID.sys`, which converts the HID usage into a scancode (`VK_RETURN`, 0x0D). This driver interfaces with `KBDCLASS.sys` (the keyboard class driver), which handles all keyboard and keypad input securely. It calls into `Win32K.sys` (optionally passing through third-party keyboard filters), all in kernel mode.

`Win32K.sys` uses `GetForegroundWindow()` to determine the active window — in this case, the browser's address bar. The message pump calls `SendMessage(hWnd, WM_KEYDOWN, VK_RETURN, lParam)`, where `lParam` encodes the repeat count, scan code, and state of modifier keys. The window's `WindowProc` processes the message queue, recognizes `VK_RETURN`, and initiates navigation.

### macOS

The interrupt triggers an event in the I/O Kit kext keyboard driver, which translates the signal into a key code passed to the macOS `WindowServer` process. `WindowServer` dispatches the event to active or listening applications through their Mach port, placing it in an event queue. Threads with sufficient privileges call `mach_ipc_dispatch` to read from the queue. This is handled by an `NSApplication` main event loop, receiving an `NSEvent` of type `NSEventTypeKeyDown`.

### GNU/Linux (X11)

The X server uses the generic event driver `evdev` to acquire the keypress. X remaps keycodes to scancodes using server-specific keymaps. The scancode is sent to the window manager (e.g., i3, Mutter, KWin), which forwards it to the focused window. The graphical API of the focused window renders the appropriate font glyph.

### GNU/Linux (Wayland)

On modern Linux desktops using Wayland, the compositor (e.g., Mutter under GNOME, KWin under KDE) receives input directly from `libinput`, bypassing the X server entirely. The compositor dispatches keyboard events to the focused Wayland surface through the `wl_keyboard` interface and the `key` event. The browser, acting as a Wayland client, receives the event through its Wayland connection and processes it natively.

---

## Parse URL

The browser now has the following information from the URL:

- **Protocol:** `https` (since google.com is on the HSTS preload list, the browser upgrades automatically)
- **Host:** `google.com`
- **Resource:** `/` (the index/root path)

---

## Is It a URL or a Search Term?

If no protocol or valid domain name is detected, the browser feeds the address bar text to the default web search engine. Typically, a special query parameter is appended to indicate the query came from the browser's URL bar (e.g., `?client=firefox-b-d` or `?source=chrome_omnibox`).

---

## Convert Non-ASCII Unicode Characters in the Hostname

The browser checks the hostname for characters outside `a–z`, `A–Z`, `0–9`, `-`, or `.`. Since `google.com` contains only ASCII characters, no conversion is needed. If the hostname contained non-ASCII characters (e.g., internationalized domain names), the browser would apply **Punycode encoding** (IDNA — Internationalized Domain Names in Applications) to the hostname. For example, `münchen.de` becomes `xn--mnchen-3ya.de`.

---

## Check HSTS List

The browser checks its **HSTS (HTTP Strict Transport Security) preload list** — a hardcoded list of domains that must only be contacted via HTTPS. Both Chrome and Firefox ship with this list baked in, and it is regularly updated.

`google.com` is on this list. The browser therefore upgrades the request to HTTPS before any packet is sent, preventing a cleartext HTTP request entirely. This is stronger than relying on a server-sent `Strict-Transport-Security` header, which would only apply after the first (potentially insecure) connection.

---

## Service Worker Intercept Check

Before any network request is made, the browser checks whether a **Service Worker** is registered for the origin (`https://google.com`). A service worker is a JavaScript file that runs in the background, separate from the web page, and can intercept, modify, or respond to network requests using its own cache.

If a matching service worker is active and controls the page, its `fetch` event fires with the outgoing request. The service worker may:

- Return a cached response immediately (no network needed).
- Fetch from the network and update its cache.
- Serve a fallback response if offline.

Google does deploy service workers on some of its properties for offline support and performance. If no service worker is registered or active for this origin, the browser proceeds normally to the network.

---

## DNS Lookup

1. The browser checks its **in-memory DNS cache** (e.g., `chrome://net-internals/#dns`).
2. If not found, the OS checks the **local hosts file** (`/etc/hosts` on Unix, `C:\Windows\System32\drivers\etc\hosts` on Windows).
3. If still not found, the OS calls its DNS resolver, typically via `getaddrinfo()` (the modern successor to `gethostbyname()`), which checks the OS-level DNS cache.
4. If not cached, a query is sent to the **configured DNS resolver** — usually the local router or the ISP's DNS server, though many users now configure DNS-over-HTTPS (DoH) or DNS-over-TLS (DoT) resolvers directly (e.g., Cloudflare 1.1.1.1, Google 8.8.8.8).

### DNS-over-HTTPS (DoH) and DNS-over-TLS (DoT)

Modern browsers and operating systems increasingly use **encrypted DNS** to prevent ISPs and network observers from seeing which domains you're resolving. DoH sends DNS queries as HTTPS requests; DoT sends them over TLS on port 853. Chrome and Firefox both support DoH natively and may use it even if the OS doesn't.

### Recursive Resolution

If the local/ISP DNS server doesn't have the answer cached, it performs recursive resolution:

1. Queries a **root nameserver** for the TLD (`.com`).
2. Queries the **TLD nameserver** for the authoritative nameserver of `google.com`.
3. Queries **Google's authoritative nameserver** (e.g., `ns1.google.com`), which returns an IP address.

Due to Google's global infrastructure, `google.com` resolves to one of many IPs depending on your geographic location and Google's load balancing — this is **Anycast routing**. The resolved IP is likely the address of a nearby Google CDN or edge PoP (Point of Presence), not a single origin server.

---

## ARP Process

To send packets on the local network, the OS needs the **MAC address** corresponding to the next-hop IP address (either the DNS server, or the default gateway).

1. The OS checks its **ARP cache** for the target IP.
2. If not cached, it sends a **Layer 2 ARP broadcast**:
   - Sender MAC: `<local NIC MAC>`
   - Sender IP: `<local IP>`
   - Target MAC: `FF:FF:FF:FF:FF:FF` (broadcast)
   - Target IP: `<next-hop IP>`
3. The target (router or host) replies with an **ARP Reply** containing its MAC address.
4. The result is stored in the ARP cache.

On IPv6 networks, **NDP (Neighbor Discovery Protocol)** replaces ARP, using ICMPv6 Neighbor Solicitation and Neighbor Advertisement messages.

---

## Opening a Socket

With the IP address resolved, the browser calls the OS's `socket()` system call, requesting a TCP socket (`AF_INET` or `AF_INET6`, `SOCK_STREAM`). The OS builds the packet through the network stack:

1. **Transport Layer:** A TCP segment is constructed. The destination port (443 for HTTPS) and a dynamic source port (chosen from the OS's ephemeral port range) are added.
2. **Network Layer:** An IP header is wrapped around the segment, containing source and destination IPs.
3. **Link Layer:** A frame header is added with the MAC address of the local NIC and the gateway's MAC address.

The packet is transmitted over Ethernet, Wi-Fi, or a cellular data interface, and travels through the network, hop by hop, until it reaches Google's edge infrastructure.

### TCP Three-Way Handshake

1. **SYN:** Client sends a packet with `SYN` set and a random initial sequence number (ISN).
2. **SYN-ACK:** Server receives `SYN`, chooses its own ISN, sets `SYN` + `ACK`, and acknowledges the client's ISN+1.
3. **ACK:** Client acknowledges, and the connection is established.

---

## TLS 1.3 Handshake

As of 2026, essentially all modern browsers and servers negotiate **TLS 1.3** (standardized in RFC 8446, 2018). TLS 1.2 is being deprecated and disabled in many configurations. Here is how TLS 1.3 works:

1. **ClientHello:** The client sends its TLS version, supported cipher suites (now limited to a small, modern set like `TLS_AES_256_GCM_SHA384`), supported key exchange groups, and a **key share** (a public key for the expected key exchange algorithm, typically X25519 or P-256). No compression is offered (compression was removed in TLS 1.3 for security reasons).

2. **ServerHello + Encrypted Extensions:** The server responds with the chosen cipher suite and its own key share. Crucially, in TLS 1.3, the server can derive the shared session key **immediately** from the key shares, so all subsequent messages — including the server's certificate — are **encrypted from this point on**.

3. **Certificate + CertificateVerify:** The server sends its certificate (signed by a trusted CA) and a digital signature proving ownership of the private key. The client verifies the certificate against its trusted CA store, and also performs:
   - **Certificate Transparency (CT) log checks**: Modern browsers (especially Chrome) require that certificates be logged to publicly auditable CT logs. Certificates without SCTs (Signed Certificate Timestamps) may be rejected.
   - **OCSP Stapling**: The server may "staple" a signed OCSP response to its TLS handshake, proving its certificate has not been revoked, without the client needing to contact the CA.

4. **Finished:** The server sends an encrypted `Finished` message. The client verifies it, sends its own `Finished`, and the handshake is complete.

### TLS 1.3 vs TLS 1.2: Key Differences

- TLS 1.3 completes in **1 round-trip** (1-RTT) instead of TLS 1.2's 2-RTT.
- TLS 1.3 supports **0-RTT (Zero Round-Trip Time Resumption)** for resumed connections: the client can send application data alongside the first handshake packet, using a pre-shared session ticket from a previous connection. This has replay attack implications and is used cautiously.
- TLS 1.3 removes weak cipher suites, RSA key exchange (which lacked forward secrecy), and MD5/SHA-1 in signatures.
- **Forward secrecy** is mandatory in TLS 1.3; all key exchanges use ephemeral Diffie-Hellman.

### If a Packet is Dropped

TCP congestion control handles packet loss. The modern algorithm on Linux is **CUBIC** (default since kernel 2.6.19); **BBR (Bottleneck Bandwidth and Round-trip propagation time)** is increasingly used on servers (including Google's). On newer systems, **QUIC handles its own congestion control** (see below).

- The sender maintains a congestion window. After slow-start (window doubles with each ACK until threshold), it grows additively.
- On packet loss, the window reduces (exponentially for CUBIC; BBR uses bandwidth estimation instead of loss as the primary signal).

---

## HTTP Protocol

### HTTP/1.1

The baseline protocol. If used, the client sends:

```
GET / HTTP/1.1
Host: google.com
Connection: keep-alive
Accept: text/html,application/xhtml+xml,...
Accept-Encoding: gzip, br, zstd
Accept-Language: en-US,en;q=0.9
...
```

HTTP/1.1 introduced persistent connections (`keep-alive`) and chunked transfer encoding. However, it suffers from **head-of-line blocking**: requests within a single connection are processed in order.

### HTTP/2

HTTP/2 (RFC 7540, 2015) remains widely deployed across the web. For many major sites and CDNs, however, HTTP/3 now handles the majority of traffic. HTTP/2's key improvements over HTTP/1.1:

- **Multiplexing:** Multiple requests/responses are sent concurrently over a single TCP connection using **streams** identified by stream IDs. This eliminates HTTP-level head-of-line blocking.
- **Header Compression (HPACK):** HTTP headers are compressed using a shared dynamic table, dramatically reducing overhead on repeat requests.
- **Server Push:** The server can proactively send resources the client hasn't yet requested (e.g., pushing CSS when the HTML is requested). Note: server push has largely fallen out of favor and is not supported in HTTP/3.
- **Binary Framing:** HTTP/2 uses a binary framing layer instead of plaintext, making it more efficient to parse.

Negotiation happens via **ALPN (Application-Layer Protocol Negotiation)** during the TLS handshake. The client advertises `h2` (HTTP/2) and `http/1.1` in its `ClientHello`; the server selects one.

HTTP/2 still suffers from **TCP-level head-of-line blocking**: if a single TCP packet is lost, all streams stall waiting for retransmission.

---

## QUIC and HTTP/3

**HTTP/3** (RFC 9114, 2022) runs over **QUIC** (RFC 9000, 2021) instead of TCP. As of 2026, HTTP/3 is supported by all major browsers and serves the majority of Google's traffic.

### How QUIC Works

QUIC is a transport protocol built on **UDP**, developed originally by Google and standardized by the IETF. It provides:

- **Built-in encryption:** QUIC integrates TLS 1.3 into the transport layer. There is no unencrypted QUIC. The TLS handshake and QUIC connection establishment happen simultaneously — a new connection takes **1-RTT**, and resumed connections take **0-RTT**.
- **Independent streams:** QUIC multiplexes streams over a single UDP connection. Unlike TCP, a lost packet only blocks the stream it belongs to — **no transport-level head-of-line blocking**.
- **Connection migration:** QUIC connections are identified by a **Connection ID** rather than a 4-tuple (source IP, source port, dest IP, dest port). This means connections survive network changes — e.g., switching from Wi-Fi to LTE without reconnecting.
- **Improved congestion control:** QUIC supports modern algorithms like BBR and has more flexibility to iterate on congestion control than TCP (which is baked into OS kernels).

### How HTTP/3 Differs from HTTP/2

HTTP/3 uses **QPACK** (instead of HPACK) for header compression, adapted for QUIC's out-of-order stream delivery. The semantics of HTTP requests/responses are otherwise the same. Server push is removed.

### Browser Discovery of HTTP/3

The browser may not know a server supports HTTP/3 on first contact. Discovery happens via:

1. **Alt-Svc response header** in an HTTP/1.1 or HTTP/2 response: `Alt-Svc: h3=":443"; ma=86400` signals that the server supports HTTP/3 on port 443 and this can be cached for 86400 seconds.
2. **DNS HTTPS records (type 65):** A newer mechanism allowing servers to advertise HTTP/3 support directly in DNS, enabling the browser to attempt HTTP/3 on the very first request without a prior HTTP/2 connection.

For google.com, which has previously been visited, the browser will likely have a cached `Alt-Svc` record and connect directly over HTTP/3.

---

## CORS and Preflight Requests

If the browser makes a **cross-origin** request — e.g., JavaScript on `maps.google.com` requesting a resource from `apis.google.com` — the browser enforces the **Same-Origin Policy** via CORS (Cross-Origin Resource Sharing).

For "simple" requests (GET with standard headers), the browser sends the request normally and attaches an `Origin` header. The server must respond with `Access-Control-Allow-Origin` for the browser to expose the response to JavaScript.

For "non-simple" requests (e.g., `POST` with `Content-Type: application/json`, `DELETE`, or custom headers), the browser first sends an **OPTIONS preflight request**:

```
OPTIONS /api/data HTTP/2
Origin: https://maps.google.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type
```

The server responds with the allowed origins, methods, and headers. Only if the preflight succeeds does the browser send the actual request. Preflight responses are cacheable (via `Access-Control-Max-Age`).

For an initial navigation to `google.com` typed directly in the address bar, CORS does not apply — it only affects JavaScript-initiated cross-origin requests.

---

## Early Hints (HTTP 103)

Before the server has finished generating the full response, it can send an **HTTP 103 Early Hints** informational response. This is a 2026-era optimization deployed by Google, Cloudflare, and other major CDNs:

```
HTTP/1.1 103 Early Hints
Link: </style.css>; rel=preload; as=style
Link: </app.js>; rel=preload; as=script
Link: <https://fonts.googleapis.com>; rel=preconnect
```

The browser receives this **before** the `200 OK` response — while the server is still processing the request (querying databases, rendering templates, etc.). The browser can immediately:

- Begin fetching preloaded resources (`rel=preload`)
- Establish preconnections to third-party origins (`rel=preconnect`)

By the time the actual `200 OK` response arrives with the full HTML, critical assets may already be partially or fully downloaded. On pages where server processing takes even 50–200ms, this can make a meaningful difference to LCP.

Early Hints works particularly well with HTTP/2 and HTTP/3 (where the server can send the informational frame on the same stream before the final response headers). It is specified in RFC 8297.

---

## HTTP Server Request Handle

Google's infrastructure (not Apache or nginx for a company at Google's scale — they use their own systems, primarily **Google Front End (GFE)**) receives the request. The steps are:

1. The server receives and parses the HTTP request: method (`GET`), host (`google.com`), path (`/`), headers.
2. It verifies that a virtual host configuration exists for `google.com`.
3. It checks that the method is permitted.
4. It checks authentication, authorization, IP-based rate limiting, and bot detection (e.g., Google has extensive bot filtering at the edge).
5. If URL rewriting rules apply (e.g., redirect `http://google.com` → `https://www.google.com`), they are applied.
6. The request is routed to the appropriate backend service (Google's search frontend). For `google.com/`, this ultimately returns the Google Search homepage.
7. If the server-side application (e.g., running Go, Java, or Python internally) needs to render dynamic content, it does so, and the output is streamed back to the client.
8. HTTP caching headers (`Cache-Control`, `ETag`, `Last-Modified`) are set on the response.

---

## CDN Edge Nodes

In practice, `google.com` does not route your request to a datacenter on the other side of the world. Google operates one of the world's largest **CDN (Content Delivery Network)** and private backbone networks.

- DNS **Anycast routing** directs your query to the nearest Google PoP (Point of Presence).
- Your request terminates at a **Google Front End** server at that PoP — geographically close to you.
- Static assets (JavaScript, CSS, images) are served directly from edge cache.
- Dynamic content (personalized search results) may be proxied from a regional or central datacenter over Google's private fiber network.
- Google's **private WAN** (interconnecting its datacenters) bypasses the public internet for internal traffic, reducing latency and improving reliability.

This is why google.com loads fast globally: your TLS handshake and HTTP request terminate within milliseconds of your location, not across an ocean.

---

## Behind the Scenes of the Browser

Once the server supplies the HTML document, the browser's rendering pipeline begins:

**Parsing → Style → Layout → Paint → Composite**

---

## HTML Parsing

The browser's rendering engine receives the HTML in chunks (typically 8kB at a time, streamed) and begins parsing before the full document arrives. This is called **progressive rendering**.

### Speculative / Preload Scanning

While the main HTML parser runs, a **preload scanner** runs concurrently, scanning ahead in the raw HTML for resources referenced with `<link rel="preload">`, `<script src="">`, `<img src="">`, etc. It dispatches these network requests immediately without waiting for the main parser to reach them. This dramatically improves performance on resource-heavy pages.

### The Parsing Algorithm

HTML cannot be parsed with a simple top-down or bottom-up grammar parser because:

- HTML is intentionally **forgiving** — browsers must handle malformed markup gracefully (there is no "invalid HTML" error shown to users).
- The parsing process is **reentrant**: `<script>` tags with `document.write()` can modify the input stream mid-parse.

The HTML5 specification defines a precise parsing algorithm with two stages: **tokenization** (converting bytes into tokens: start tags, end tags, text, comments, doctypes) and **tree construction** (inserting tokens into the DOM tree).

### DOM Construction

The output of parsing is the **DOM (Document Object Model)** — a tree of element nodes, attribute nodes, and text nodes. The root is the `Document` object. The DOM is the live, scriptable representation of the page structure.

### When Parsing Encounters Resources

- **CSS (`<link rel="stylesheet">`):** Parsing continues, but **rendering is blocked** until the stylesheet is fetched and processed. CSS is render-blocking because the browser needs the full CSSOM to calculate styles.
- **Synchronous `<script>` without `async`/`defer`:** Both parsing and rendering **halt** until the script is fetched and executed. This is why placing scripts at the bottom of `<body>` or using `defer`/`async` attributes matters.
- **`<script defer>`:** Fetched asynchronously; executed after the document is parsed, in order.
- **`<script async>`:** Fetched asynchronously; executed as soon as it downloads, potentially out of order.
- **`<script type="module">`:** Deferred by default.
- **Images, fonts:** Non-blocking for parsing; may affect layout and cause repaints when they load.

---

## CSS Interpretation

1. CSS files, `<style>` tag contents, and inline `style` attributes are parsed using the CSS lexical and syntax grammar.
2. Each CSS file is parsed into a **CSSStyleSheet object** containing rules with selectors and declarations.
3. The **CSSOM (CSS Object Model)** is built, mirroring the DOM in structure.
4. **Cascade and specificity** are computed: for each element, the browser determines the final computed value of every CSS property by resolving inheritance, specificity conflicts, and the cascade order (user-agent styles < author styles < `!important`).
5. **CSS Custom Properties (variables)** are resolved at this stage.
6. Modern browsers also support **CSS Layers** (`@layer`) and **CSS Nesting**, which affect cascade resolution.

---

## JavaScript Execution and the Event Loop

JavaScript runs on a **single thread** in the browser's JS engine (V8 in Chrome/Edge, SpiderMonkey in Firefox, JavaScriptCore in Safari).

### The Event Loop

The JS engine operates with:

- **Call Stack:** Currently executing functions.
- **Task Queue (Macrotask Queue):** Callbacks from `setTimeout`, `setInterval`, I/O, UI events.
- **Microtask Queue:** Callbacks from `Promise.then()`, `queueMicrotask()`, `MutationObserver`. Microtasks are drained completely after each task, before the next task runs.
- **Rendering:** The browser attempts to repaint once per frame (typically every ~16ms at 60fps). A repaint is scheduled **after the current task completes and all microtasks are drained** — never mid-task or mid-microtask. If a long-running task occupies the main thread for multiple frame budgets, rendering is delayed for that entire duration (causing jank).

### Modern JS Features Relevant to Loading

- **ES Modules (`import`/`export`):** Natively supported; loaded with `<script type="module">`, deferred by default, support static analysis for bundling.
- **Dynamic `import()`:** Enables code splitting — loading JavaScript chunks on demand.
- **Web Workers / Worklets:** Allow JS to run off the main thread. Worklets are specialized (e.g., `PaintWorklet` for Houdini CSS).
- **WebAssembly (WASM):** Near-native execution speed for computationally intensive code (e.g., codecs, games, image processing), runs alongside JS.

---

## Page Rendering

The rendering pipeline in a modern browser (e.g., Chromium's **Blink** engine with **Skia/Graphite** rendering, Firefox's **Gecko** with **WebRender**):

1. **Style:** For each DOM node, compute the final value of all CSS properties by applying the CSSOM. This produces the **computed style**.

2. **Layout (Reflow):** Build the **layout tree** (previously "render tree") from the DOM and computed styles, excluding `display: none` elements. Calculate the size and position of every element on the page, handling block flow, flexbox, grid, floats, and positioned elements.

3. **Layerization:** The browser identifies which elements should be **promoted to their own compositor layers** (e.g., elements with `transform`, `opacity`, `will-change`, `<video>`, `<canvas>`, `position: fixed`). Layers allow parts of the page to be repainted and animated without affecting others.

4. **Paint:** For each layer, the browser records a list of **paint operations** (draw rectangle, draw text, draw image, etc.) — this is a **display list**, not direct pixel drawing. Chromium uses **SkPicture** for this.

5. **Rasterization:** The display list is rasterized into bitmap tiles. Modern browsers rasterize on the **GPU (using the GPU Process)** using APIs like Skia with Vulkan/Metal/Dawn (Chrome's **Graphite** backend), or directly via WebRender in Firefox (which skips traditional rasterization and generates GPU draw calls directly from the display list).

6. **Compositing:** The compositor thread (separate from the main thread) assembles the rasterized tiles from each layer into the final frame and submits GPU commands. This allows scrolling and CSS `transform`/`opacity` animations to run at 60fps (or higher on high-refresh displays) **without touching the main thread**, even while JavaScript is running.

### Core Web Vitals (Performance Metrics)

Modern browsers measure and report:

- **LCP (Largest Contentful Paint):** Time until the largest visible content element is rendered.
- **CLS (Cumulative Layout Shift):** Measures unexpected layout shifts (e.g., images loading without reserved space pushing text down).
- **INP (Interaction to Next Paint):** Replaces FID; measures responsiveness to user interactions (clicking, typing).

These are used by Google as ranking signals and are observable in DevTools and via the `PerformanceObserver` API.

---

## GPU Rendering

The GPU excels at the massively parallel floating-point calculations required for rendering. The browser's GPU process communicates with the GPU via a platform-appropriate API:

- **Windows:** Direct3D 12 or Vulkan
- **macOS:** Metal
- **Linux:** Vulkan or OpenGL
- **Cross-platform (Chromium):** **Dawn** (WebGPU's implementation), which abstracts the above APIs
- **Web standard:** **WebGPU** — the modern successor to WebGL — exposes GPU compute and rendering capabilities to web applications natively, enabling workloads like ML inference in the browser (e.g., running transformer models via `@tensorflow/tfjs` with a WebGPU backend).

The GPU renders frames asynchronously. Completed frames are sent to the **Window Server** (DWM on Windows, Quartz Compositor on macOS, the Wayland compositor on Linux) for display.

---

## Post-Rendering and User-Induced Execution

After the initial paint, the browser continues to work:

- **`DOMContentLoaded` event:** Fires when the HTML is fully parsed and the DOM is ready (deferred scripts have run). CSS and images may not be loaded yet.
- **`load` event:** Fires when all resources (images, CSS, scripts) are fully loaded.
- **Lazy-loaded images and iframes:** Resources with `loading="lazy"` are not fetched until they approach the viewport.
- **`IntersectionObserver`:** Allows JavaScript to efficiently respond to elements entering or leaving the viewport, powering lazy loading and infinite scroll.
- **`requestAnimationFrame`:** Schedules JavaScript to run just before the next repaint, enabling smooth animations without blocking the rendering pipeline.
- **Google's specific behavior:** Google Search renders results and then instruments user interactions (clicks, scroll depth, query refinement) with analytics. Service workers (where registered) intercept subsequent navigations for faster page loads.

---

## Summary: The Modern Stack

```
Keypress
  → OS event system (Wayland / Win32 / Cocoa)
    → Browser URL bar (speculative preconnect)
      → HSTS preload check → HTTPS enforced
        → Service Worker check
          → Encrypted DNS (DoH/DoT)
            → DNS Anycast → Google PoP
              → ARP / NDP for local gateway
                → TCP 3-way handshake (or QUIC 1-RTT)
                  → TLS 1.3 handshake (1-RTT, OCSP stapling, CT logs)
                    → HTTP/3 over QUIC (or HTTP/2 over TLS/TCP)
                      → Google Front End (CDN edge, not origin)
                        → HTTP 103 Early Hints → browser prefetches assets
                          → Response streams HTML
                          → Preload scanner fires parallel fetches
                            → DOM + CSSOM constructed
                              → Layout → Layerization → Paint → GPU composite
                                → Frame displayed @ 60fps+
                                  → Event loop + Service Workers handle further interaction
```

---

*This document is licensed under [Creative Commons Zero (CC0)](https://creativecommons.org/publicdomain/zero/1.0/) — in the spirit of the original [alex/what-happens-when](https://github.com/alex/what-happens-when). Updated by [KhanhKhuat1504](https://github.com/KhanhKhuat1504) with the assistance of [Claude.ai](https://claude.ai).*
