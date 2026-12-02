# Day 10 – HTTP Requests and Responses

## Objective
Understand how HTTP communication works between a web browser and a web server, including HTTP methods, status codes, headers, and response bodies.

## 1. What is HTTP?

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between clients and web servers.

Example:
When a user visits a website, the browser sends an HTTP request to the server, and the server returns an HTTP response.

## 2. HTTP Request

An HTTP request is a message sent by a client to a server to request a resource or perform an operation.

### Example HTTP Request

```http
GET / HTTP/1.1
Host: neverssl.com
User-Agent: Mozilla/5.0
Accept: text/html
```

### Components of an HTTP Request

| Component | Description |
|---|---|
| Request Method | Specifies the action to perform |
| Request URI | Identifies the requested resource |
| HTTP Version | Specifies the HTTP protocol version |
| Host | Identifies the destination server |
| User-Agent | Provides client or browser information |
| Accept | Specifies acceptable response content types |

## 3. HTTP Methods

HTTP methods specify the action that a client wants to perform.

| Method | Purpose |
|---|---|
| GET | Retrieve information from a server |
| POST | Submit data to a server |
| PUT | Create or replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers without the response body |
| OPTIONS | Discover supported communication methods |

## 4. HTTP Response

An HTTP response is the message returned by the server after processing a client's request.

### Example HTTP Response

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 3961
```

### Components of an HTTP Response

- Status Line: Contains the HTTP version and status code.
- Response Headers: Provide additional information about the response.
- Response Body: Contains the requested content, such as HTML.

## 5. HTTP Status Codes

HTTP status codes indicate the result of a client's request.

| Status Code | Meaning |
|---|---|
| 200 OK | Request successful |
| 201 Created | Resource successfully created |
| 301 Moved Permanently | Resource permanently redirected |
| 302 Found | Temporary redirection |
| 400 Bad Request | Invalid request |
| 401 Unauthorized | Authentication required |
| 403 Forbidden | Access is not permitted |
| 404 Not Found | Requested resource not found |
| 500 Internal Server Error | Server encountered an error |
| 503 Service Unavailable | Server temporarily unavailable |

### Status Code Categories

- 1xx – Informational responses
- 2xx – Successful responses
- 3xx – Redirection responses
- 4xx – Client error responses
- 5xx – Server error responses

## 6. HTTP Headers

HTTP headers provide additional information about requests and responses.

### Common Request Headers
- Host
- User-Agent
- Accept
- Cookie
- Authorization
- Content-Type

### Common Response Headers
- Server
- Content-Type
- Content-Length
- Set-Cookie
- Cache-Control
- Location

## 7. HTTP vs HTTPS

| HTTP | HTTPS |
|---|---|
| Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| Does not encrypt HTTP traffic | Protects traffic using TLS encryption |
| Default port 80 | Default port 443 |
| Data can be exposed during transmission | Provides confidentiality and integrity in transit |

## 8. HTTP Analysis Using Burp Suite

Burp Suite can be used to inspect HTTP requests and responses.

Basic workflow:

1. Open Burp Suite.
2. Open the built-in browser.
3. Visit an authorized test website.
4. Navigate to Proxy → HTTP History.
5. Select an HTTP request.
6. Inspect the request method, URL, headers, and response.
7. Examine the returned status code and response headers.

## 9. Security Importance

Understanding HTTP requests and responses helps security testers identify:

- Sensitive information exposed in requests.
- Insecure cookie configurations.
- Improper authentication handling.
- Unauthorized access issues.
- Information disclosure through response headers.
- Insecure communication.

## Conclusion

HTTP is an essential protocol for web communication. Understanding its methods, headers, status codes, requests, and responses provides a foundation for web application security testing using tools such as Burp Suite.

**Next Topic:** Day 11 – OWASP ZAP Fundamentals.
