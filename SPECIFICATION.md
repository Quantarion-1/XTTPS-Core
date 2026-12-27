# XTTPS (eXtended Hypertext Transfer Protocol Secure)
HTTPS establishes trust in the connection. XTTPS proposes an additional layer of trust in the application being delivered,
allowing it to request extended execution capabilities (such as extra memory size).

Designed primarily for resource-intensive web applications that require capabilities beyond those ordinarily available to websites.
XTTPS introduces an additional layer of application verification and resource authorization.

Its purpose is to bring heavy applications, large scale games, creative software and local AI models to
compatible browsers without abandoning browser isolation.

## How does it work?
1. The browser connects to an XTTPS server using default QUIC and TLS 1.3, verifying the server's identity and encrypting communication.
2. The server supplies a signed document called an X-Attest manifest. It identifies the application,
describes its expected code and assets, and declares the capabilities it requests.
3. The browser then verifies the manifest against a trusted signing authority. It then determines which requested capabilities may be granted 
according to user permissions, device resources and security policies.
4. The application runs inside an isolated browser context. Approved capabilities become available through a dedicated interface called ´window.xttps´.
5. The browser monitors resource usage, verifies protected assets as they arrive and
withdraws extended permissions when trust or security requirements are violated.

## How is it different?
An authorized application may request additional memory beyond the current ordinary engine limits.
The browser manages these requests according to available resources and configured limits.
Applications can't claim "unlimited" RAM or directly access arbitrary system memory without being granted to.

## Quick note
XTTPS doesn't remove the browser sandbox. Instead, it proposes extending what an isolated application can request through controlled browser interfaces.
