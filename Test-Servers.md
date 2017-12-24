SSRF Proxy includes test HTTP servers vulnerable to SSRF. These servers are used by the integration test suites.

The [SSRFProxy::HTTP](https://github.com/bcoles/ssrf_proxy/tree/master/test/integration/http) and 
[SSRFProxy::Server](https://github.com/bcoles/ssrf_proxy/tree/master/test/integration/server) integration tests contain configuration examples for exploiting these vulnerabilities with SSRF Proxy.

### WEBrick Server

```
./test/common/http_server.rb
```

Several SSRF vulnerabilities are exposed:

* /net_http
* /net_http_blind
* /openuri
* /curl
* /curl_proxy
* /typhoeus

### PHP Server

```
php -S 127.0.0.1:8087 -t ./test/common/php/
```

The `readfile.php` file is vulnerable to SSRF using PHP's `readfile()` method in the `url` parameter.
