## Options

* [[Server Options|Configuration#server options]]
  * [[Port|Configuration#port]]
  * [[Interface|Configuration#interface]]
* [[Connection Options|Configuration#connection options]]
  * [[Proxy|Configuration#proxy]]
  * [[Insecure|Configuration#insecure]]
  * [[Timeout|Configuration#timeout]]
* [[SSRF Request Options|Configuration#ssrf request options]]
  * [[URL|Configuration#url]]
  * [[Method|Configuration#method]]
  * [[Post Data|Configuration#post data]]
  * [[Cookie|Configuration#cookie]]
  * [[User-Agent|Configuration#user agent]]
  * [[IP Encoding|Configuration#ip encoding]]
  * [[Rules|Configuration#rules]]
* [[HTTP Response Modification|Configuration#http response modification]]
  * [[Match|Configuration#match]]
  * [[Strip Headers|Configuration#strip]]
  * [[Decode HTML|Configuration#decode html]]
  * [[Guess Status|Configuration#guess status]]
  * [[Guess Content Type|Configuration#guess mime]]
* [[Client Request Modification|Configuration#client request modification]]
  * [[Forward Cookies|Configuration#guess status]]
  * [[Cookies to URI|Configuration#cookies to uri]]
  * [[Request body to URI|Configuration#request body to uri]]
  * [[Authentication to URI|Configuration#authentication to uri]]
  * [[IP Encoding|Configuration#ip encoding]]

---

## Server Options

The server options options apply to the `./bin/ssrf-proxy` proxy server tool and are not supported by the `SSRFProxy::HTTP` Ruby library.


### Port

Listen port (Default: 8081).

* `-p, --port=PORT`

### Interface

Listen interface (Default: 127.0.0.1)

* `--interface=IP`

---

## Connection Options

### Proxy

Upstream HTTP proxy

* `--proxy=PROXY`
* `opts[:proxy]`

### Insecure

Skip server SSL certificate validation.

* `--insecure`
* `opts[:insecure]`

### Connection Timeout

Connection timeout in seconds (Default: 10)

* `--timeout=SECONDS`
* `opts[:timeout]`

***


## SSRF Request Options

### URL

SSRF URL with 'xxURLxx' placeholder

* `-u, --url=URL`

### Method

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


### IP Encoding

Encode IP address for blacklist evasion. (Modes: int, ipv6, oct, hex, dotted_hex) (Default: none)

* `--ip-encoding=MODE`
* `opts[:ip_encoding]`


### Rules

Rules for parsing client request for `xxURLxx`. (separated by ',') (Default: none)

* `--rules=RULES`
* `opts[:rules]`

Rules are executed in the order in which they are supplied.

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

### Decode HTML

Decodes HTML entities in the HTTP response body.

* `--decode-html`
* `opts[:decode_html]`

### Guess Status

Checks for common strings in the response
(such as common page titles and application
error messages) to infer the appropriate
HTTP response status code and message.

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

Forward client HTTP cookies through proxy to SSRF server.

* `--forward-cookies`
* `opts[:forward_cookies]`

### Cookies to URI

Add client request cookies to URI query.

* `--cookies-to-uri`
* `opts[:cookies_to_uri]`

### Request body to URI

Add client request body to URI query.

* `--body-to-uri`
* `opts[:body_to_uri]`

### Authentication to URI

Move HTTP basic authentication credentials to URI. (Example: http://[user:pass]@host/)

* `--auth-to-uri`
* `opts[:auth_to_uri]`

### IP Encoding

Encode client request host IP address. (Modes: int, ipv6, oct, hex, dotted_hex)

* `--ip-encoding`
* `opts[:ip_encoding]`