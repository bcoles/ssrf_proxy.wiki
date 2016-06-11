## Options

* [[Server Options|Configuration#server options]]
  * [[Port|Configuration#port]]
  * [[Interface|Configuration#interface]]
* [[Connection Options|Configuration#connection options]]
  * [[Proxy|Configuration#proxy]]
  * [[Insecure|Configuration#insecure]]
  * [[Timeout|Configuration#connection timeout]]
* [[SSRF Request Options|Configuration#ssrf request options]]
  * [[URL|Configuration#url]]
  * [[Method|Configuration#method]]
  * [[Post Data|Configuration#post data]]
  * [[Cookie|Configuration#cookie]]
  * [[User-Agent|Configuration#user agent]]
  * [[Rules|Configuration#rules]]
* [[HTTP Response Modification|Configuration#http response modification]]
  * [[Match|Configuration#match]]
  * [[Strip Headers|Configuration#strip headers]]
  * [[Decode HTML|Configuration#decode html]]
  * [[Unescape|Configuration#unescape]]
  * [[Guess Status|Configuration#guess status]]
  * [[Guess Content Type|Configuration#guess content type]]
  * [[Timeout OK|Configuration#timeout ok]]
  * [[Ask Password|Configuration#ask password]]
* [[Client Request Modification|Configuration#client request modification]]
  * [[Forward Method|Configuration#forward method]]
  * [[Forward Headers|Configuration#forward headers]]
  * [[Forward Body|Configuration#forward body]]
  * [[Forward Cookies|Configuration#forward cookies]]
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

Upstream HTTP proxy. Supported proxies: http, https, socks.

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

Decodes HTML entities in response body.

* `--decode-html`
* `opts[:decode_html]`

### Unescape

Unescape special characters in response body.

* `--unescape`
* `opts[:unescape]`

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

### Timeout OK

Replaces timeout HTTP status code 504 with 200.

* `--timeout-ok`
* `opts[:timeout_ok]`

### Ask Password

Prompt for password on authentication failure.
Adds a 'WWW-Authenticate' HTTP header to the
response if the response code is 401.

* `--ask-password`
* `opts[:ask_password]`


***


## Client Request Modification

### Forward Method

Forward client request method through proxy to SSRF server.

* `--forward-method`
* `opts[:forward_method]`

### Forward Headers

Forward all client request headers through proxy to SSRF server.

* `--forward-headers`
* `opts[:forward_headers]`

### Forward Body

Forward client request body through proxy to SSRF server.

* `--forward-body`
* `opts[:forward_body]`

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