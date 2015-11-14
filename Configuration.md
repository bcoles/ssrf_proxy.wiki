## Server Options

### Port

Listen port (Default: 8081).

This option is used only by the `bin/ssrf-proxy` tool and is not supported by the `SSRFProxy::HTTP` Ruby library.

* `-p, --port=PORT`

### Interface

Listen interface (Default: 127.0.0.1)

This option is used only by the `bin/ssrf-proxy` tool and is not supported by the `SSRFProxy::HTTP` Ruby library.

* `--interface=IP`


### Proxy

Upstream HTTP proxy

* `--proxy=PROXY`
* `opts[:proxy]`


***


## SSRF Request Options

### URL

SSRF URL with 'xxURLxx' placeholder

* `-u, --url=URL`

### HTTP Method

HTTP method (GET/POST/HEAD) (Default: GET)

* `--method=METHOD`
* `opts[:method]`

### POST Data

HTTP post data

* `--post-data=DATA`
* `opts[:post_data]`

### Cookie

HTTP cookies (separated by ';')

* `--cookie=COOKIE`
* `opts[:cookie]`

### User-Agent

HTTP user-agent (Default: Mozilla/5.0)

* `--user-agent=AGENT`
* `opts[:user_agent]`

### Connection Timeout

Connection timeout in seconds (Default: 10)

* `--timeout=SECONDS`
* `opts[:timeout]`

### IP Encoding

Encode IP address for blacklist evasion. (Modes: int, ipv6, oct, hex) (Default: none)

* `--ip-encoding=MODE`
* `opts[:ip_encoding]`

The following encodings are defined in [./lib/ssrf_proxy/http.rb](https://github.com/bcoles/ssrf_proxy/blob/master/lib/ssrf_proxy/http.rb):

```ruby
    when 'int'
      new_host = url.to_s.gsub!(host, "#{ip.to_u32}")
    when 'ipv6'
      new_host = url.to_s.gsub!(host, "#{ip.to_ipv6}")
    when 'oct'
      new_host = url.to_s.gsub!(host, "0#{ip.to_u32.to_s(8)}")
    when 'hex'
      new_host = url.to_s.gsub!(host, "0x#{ip.to_u32.to_s(16)}")
```

### Rules

Rules for parsing client request for `xxURLxx`. (separated by ',') (Default: none)

* `--rules=RULES`
* `opts[:rules]`

Rules are executed in the order in which they are supplied. The following rules are defined in [./lib/ssrf_proxy/http.rb](https://github.com/bcoles/ssrf_proxy/blob/master/lib/ssrf_proxy/http.rb):

```ruby
      when 'noproto'
        str = str.gsub(/^https?:\/\//, '')
      when 'nossl', 'http'
        str = str.gsub(/^https:\/\//, 'http://')
      when 'ssl', 'https'
        str = str.gsub(/^http:\/\//, 'https://')
      when 'base64'
        str = Base64.encode64(str).chomp
      when 'md4'
        str = OpenSSL::Digest::MD4.hexdigest(str)
      when 'md5'
        md5 = Digest::MD5.new
        md5.update str
        str = md5.hexdigest
      when 'sha1'
        str = Digest::SHA1.hexdigest(str)
      when 'reverse'
        str = str.reverse
      when 'urlencode'
        str = CGI.escape(str)
      when 'urldecode'
        str = CGI.unescape(str)
```

***


## HTTP Response Modification

### Match

Regex to match response body content.
(Default: \A(.+)\z)

* `--match=REGEX`
* `opts[:match]`

### Strip Headers

Headers to remove from the response.
(separated by ',') (Default: none)

* `--strip=HEADERS`
* `opts[:strip]`

### Guess Status
Replaces response status code and message
headers (determined by common strings in the
response body, such as 404 Not Found.)

* `--guess-status`
* `opts[:guess_status]`

### Guess Content Type

Replaces response content-type header with the
appropriate mime type (determined by the file
extension of the requested resource.)

* `--guess-mime`
* `opts[:guess_mime]`


***


## Client Request Modification

### Forward Cookies

Forward client HTTP cookies through proxy to
SSRF server.

* `--forward-cookies`
* `opts[:forward_cookies]`

### Request body to URI

Convert POST parameters to GET parameters.

* `--body-to-uri`
* `opts[:body_to_uri]`

### Authentication to URI

Move HTTP basic authentication credentials
to URI. (Example: http://[user:pass]@host/)

* `--auth-to-uri`
* `opts[:auth_to_uri]`
