
**Is SSRF via XXE supported?**

Yes, check out the [[XXE|Example-Usage#xxe]] example on the [[Example Usage|Example-Usage]] page.

**Is request smuggling supported?**

No

**Is HTTP CONNECT tunneling supported?**

Yes. HTTP CONNECT tunneling is supported, however SSL tunneling is not supported.

**Is proxychains supported?**

Yes. HTTP CONNECT tunneling is supported, however SSL tunneling is not supported.

Check out the [[proxychains|Example-Usage#proxychains]] example on the [[Example Usage|Example-Usage]] page.

**Is SSL Tunneling supported?**

No.

**Are client HTTPS requests supported?**

Yes, HTTPS requests are supported by the `SSRFProxy::HTTP` Ruby library.

However, SSL tunneling is not supported by the `bin/ssrf-proxy` tool.

**Does SSRF Proxy support any protocols other than HTTP(S)?**

No.

