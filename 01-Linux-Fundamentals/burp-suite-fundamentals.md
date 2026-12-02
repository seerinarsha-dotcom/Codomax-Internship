# Day 9 – Burp Suite Fundamentals

## Objective
Learn the fundamentals of Burp Suite and understand how it works as an intercepting proxy to analyze HTTP requests.

## Tools Used
- Kali Linux
- Burp Suite Community Edition
- Burp Suite Built-in Browser
- NeverSSL (`http://neverssl.com/`)

## 1. Starting Burp Suite
- Opened Burp Suite in Kali Linux.
- Accessed the Burp Suite dashboard.
- Explored the Proxy section.

## 2. Checking Proxy Listener
Verified the proxy listener configuration.

- Interface: `127.0.0.1`
- Port: `8080`
- Status: Running

The proxy listener allows browser traffic to pass through Burp Suite for inspection.

## 3. Testing Proxy Connectivity
Tested the internet connection through Burp's proxy using:

```bash
curl -x http://127.0.0.1:8080 -I --max-time 10 http://neverssl.com
```

Result: Received `HTTP/1.1 200 OK`.

This confirmed that the Burp proxy listener was working and could forward HTTP requests.

## 4. Using Burp's Built-in Browser
- Opened the built-in browser from Proxy.
- Visited `http://neverssl.com/`.
- Confirmed that the website loaded successfully.

## 5. Intercepting HTTP Requests
- Navigated to Proxy → Intercept.
- Enabled request interception.
- Refreshed the website in the built-in browser.
- Observed HTTP requests in Burp Suite.

Example of an HTTP request:

```http
GET / HTTP/1.1
Host: neverssl.com
User-Agent: ...
Accept: ...
```

Note: Browser background requests may also appear, including requests to Google services.

## Key Concepts Learned

### What is Burp Suite?
Burp Suite is a web application security testing tool used to inspect, intercept, and modify HTTP/HTTPS traffic.

### What is a Proxy?
A proxy acts as an intermediary between a client (browser) and a web server.

### What is Intercept?
Intercept allows us to pause HTTP requests and inspect them before they reach the destination server.

### Important HTTP Request Components
- **GET:** HTTP method used to request a resource.
- **Host:** Specifies the destination server.
- **User-Agent:** Identifies the browser or client.
- **Accept:** Indicates the content types the client can accept.

## Day 9 Outcome
- Started Burp Suite successfully.
- Verified the proxy listener on port 8080.
- Tested proxy connectivity using curl.
- Opened the built-in browser.
- Practiced intercepting browser HTTP traffic.

## Conclusion
Learned how Burp Suite works as an intercepting proxy and how HTTP requests can be captured and inspected for web application security testing.

**Next Topic:** Day 10 – HTTP Requests and Responses.
