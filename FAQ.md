Frequently asked questions:

* Is SSRF via XXE supported?
* Is request smuggling supported?
* Are unsafe redirects supported?
* Are persistent HTTP connections supported?
* Is HTTP CONNECT tunneling supported?
* Is proxychains supported?
* Is SSL Tunneling supported?
* Are client HTTPS requests supported?
* Are any protocols other than HTTP(S) supported?
* Are SSRF requiring multiple requests supported?
* Are upstream proxies supported?
* Is it possible to chain multiple SSRF together?

---

**Is SSRF via XXE supported?**

Yes, check out the [[XXE|Configuration Examples#xxe]] example on the [[Configuration Examples|Configuration Examples]] page.

---

**Is request smuggling supported?**

No, request smuggling / HTTP request splitting is not supported.

---

**Are unsafe HTTP redirects supported?**

No, exploitation of SSRF via unsafe HTTP redirects is not supported.

---

**Are persistent HTTP connections supported?**

No, HTTP Keep-Alive / `Connection: keep-alive` is not supported. Every client request requires a new TCP connection.

---

**Is HTTP CONNECT tunneling supported?**

The HTTP `CONNECT` verb is supported. SSRF Proxy will attempt to connect to the destination server via the configured SSRF and, if successful, will send the subsequent client HTTP request.

Note that only one HTTP request is permitted for every CONNECT request. As such, using SSRF Proxy as a CONNECT proxy will result in two requests to the SSRF server for every client request.

SSL tunneling is not supported.

---

**Is proxychains supported?**

Yes. Check out the [[proxychains|Supported Tools#proxychains]] example on the [[Supported Tools|Supported Tools]] page.

The HTTP `CONNECT` verb is supported. SSRF Proxy will attempt to connect to the destination server via the configured SSRF and, if successful, will send the subsequent client HTTP request.

Note that only one HTTP request is permitted for every CONNECT request. As such, using SSRF Proxy as a CONNECT proxy will result in two requests to the SSRF server for every client request.

SSL tunneling is not supported.

---

**Is SSL Tunneling supported?**

No.

---

**Are client HTTPS requests supported?**

Yes, HTTPS requests are supported by the `SSRFProxy::HTTP#send_uri()` method in the Ruby library.

The SSRF Proxy server is not a HTTPS proxy and does not support SSL tunneling, however a workaround exists.

When the `ssl` [[rule|Configuration#rules]] is specified SSRF Proxy will change the URL scheme to `https` for *all* client requests. This effectively allows communications with third-party servers using HTTPS. Note that changing the rules requires restarting the proxy.

---

**Are any protocols other than HTTP(S) supported?**

No.

---

**Are SSRF requiring multiple HTTP requests supported?**

No.

---

**Are upstream proxies supported?**

Yes. HTTP, HTTPS and SOCKS [[proxies|Configuration#proxy]] are supported.

---

**Is it possible to chain multiple SSRF together?**

Yes, SSRF Proxy can be specified as an upstream HTTP proxy to another instance of SSRF Proxy with [[--proxy|Configuration#proxy]] from the command line.

Using Ruby, this could be achieved by making use of `SSRFProxy::Server` with `opts[:proxy]`. It is not possible to use a `SSRFProxy::HTTP` object as a proxy in a call to `Net::HTTP.new`.
