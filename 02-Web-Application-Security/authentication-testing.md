# HTTP Request and Response Analysis

## 1. Objective
To understand how web browsers and web servers communicate using HTTP and how to inspect HTTP requests and responses during web application security testing.

## 2. Lab Environment
- Operating System: Kali Linux
- Browser: Mozilla Firefox
- Testing Tool: Burp Suite
- Target Application: OWASP Juice Shop (local environment)
- Lab Address: `http://juice.local:3000`

## 3. HTTP Fundamentals

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between clients and web servers.

### HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieves information from a server |
| POST | Sends data to a server |
| PUT | Updates or replaces a resource |
| DELETE | Deletes a resource |
| PATCH | Partially updates a resource |

### HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 OK | Request successful |
| 301 Moved Permanently | Resource has moved |
| 304 Not Modified | Cached resource can be reused |
| 401 Unauthorized | Authentication is required or failed |
| 403 Forbidden | Access is not permitted |
| 404 Not Found | Resource not found |

## 4. Practical Request Analysis

During the Juice Shop lab, I inspected HTTP requests using Burp Suite.

### Example Request

```http
GET /rest/basket/6 HTTP/1.1
Host: juice.local:3000
```

**Explanation:**
- `GET`: HTTP method used to retrieve information.
- `/rest/basket/6`: Requested API endpoint.
- `HTTP/1.1`: HTTP protocol version.
- `Host`: Specifies the target server.

### Example Response Observation

The request returned:

- Status: `200 OK`
- Protocol: `HTTP/1.1`

This indicated that the server successfully processed the request.

## 5. HTTP Response Headers

I studied the following response headers:

| Header | Purpose |
|---|---|
| Content-Type | Indicates the type of returned content |
| Server | Provides information about the web server |
| ETag | Helps validate cached resources |
| Cache-Control | Defines caching behavior |
| Set-Cookie | Sends cookies from server to browser |

### Practical Observations

- `Content-Type: image/vnd.microsoft.icon` indicates an icon image.
- `User-Agent` identifies the browser and platform information sent by the client.
- `ETag` helps with resource validation and caching.
- A webpage may generate multiple HTTP requests to load different resources.

## 6. Burp Suite Usage

I used Burp Suite to:
- Intercept browser HTTP traffic.
- Inspect HTTP request and response headers.
- View request methods and status codes.
- Analyze API endpoints.
- Understand how browser requests communicate with the server.

## 7. Key Learnings

- Understood the HTTP request-response lifecycle.
- Learned common HTTP methods and status codes.
- Identified important request and response headers.
- Practiced inspecting HTTP traffic using Burp Suite.
- Understood the role of cookies, sessions, and caching in web applications.

## 8. Conclusion

This practical exercise improved my understanding of HTTP communication and provided hands-on experience analyzing web application traffic using Burp Suite in a local testing environment.

**Environment:** Authorized local OWASP Juice Shop lab.
