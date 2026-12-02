# Day 11 – OWASP ZAP Fundamentals

## Objective
Understand OWASP ZAP, its features, and how it helps identify potential security vulnerabilities in web applications.

## 1. What is OWASP ZAP?

OWASP ZAP stands for Open Worldwide Application Security Project Zed Attack Proxy.

It is a free, open-source web application security testing tool used to identify potential vulnerabilities in web applications.

It works as an intercepting proxy between a browser and a web application.

## 2. Main Features of OWASP ZAP

### 1. Intercepting Proxy
Allows security testers to inspect HTTP and HTTPS requests and responses between the browser and server.

### 2. Passive Scanning
Analyzes captured traffic without actively sending attack payloads to the target application.

### 3. Active Scanning
Sends test requests to identify potential vulnerabilities. It should only be used against applications for which testing is explicitly authorized.

### 4. Spider
Automatically discovers links and resources within a web application.

### 5. AJAX Spider
Helps discover content in modern web applications that use JavaScript.

### 6. Alerts
Displays potential security issues discovered during testing.

## 3. OWASP ZAP Architecture

Basic communication flow:

```text
+------------------+
|     Browser      |
+------------------+
         |
         | HTTP/HTTPS Request
         v
+------------------+
|    OWASP ZAP     |
|  Intercepting    |
|      Proxy       |
+------------------+
         |
         | Forward Request
         v
+------------------+
|   Web Server     |
+------------------+
         |
         | HTTP Response
         v
+------------------+
|    OWASP ZAP     |
+------------------+
         |
         | Response
         v
+------------------+
|     Browser      |
+------------------+
```

## 4. Types of Scanning

| Passive Scanning | Active Scanning |
|---|---|
| Analyzes existing traffic | Sends additional test requests |
| Does not intentionally attack the application | Actively tests for vulnerabilities |
| Generally safer for normal testing | Can affect application data or behavior |
| Identifies potential security issues | Tests for specific security weaknesses |

## 5. Common Vulnerabilities ZAP Can Help Identify

- Cross-Site Scripting (XSS)
- SQL Injection indicators
- Missing security headers
- Insecure cookies
- Information disclosure
- Server configuration weaknesses
- Potentially unsafe HTTP methods

Note: ZAP alerts are findings that require manual verification. A scanner alert does not automatically prove that a vulnerability is exploitable.

## 6. Basic OWASP ZAP Workflow

1. Open OWASP ZAP.
2. Start a new session.
3. Configure the browser to use ZAP as its proxy, if required.
4. Open an authorized test web application.
5. Browse the application to generate HTTP traffic.
6. Inspect the Sites tree and History tab.
7. Review passive scan alerts.
8. Record findings and recommendations.
9. Perform active scanning only in an authorized testing environment.

## 7. Security Best Practices

- Test only applications you own or have permission to assess.
- Prefer passive scanning when learning the fundamentals.
- Use dedicated test environments.
- Avoid scanning production applications without authorization.
- Verify scanner findings manually.
- Document vulnerabilities and their possible impact.
- Recommend suitable security fixes.

## 8. Burp Suite vs OWASP ZAP

| Burp Suite | OWASP ZAP |
|---|---|
| Web application security testing platform | Open-source web application security testing tool |
| Community and commercial editions | Free and open-source |
| Proxy, Repeater, Intruder and other tools | Proxy, Spider, Passive Scanner and Active Scanner |
| Widely used for manual web security testing | Supports automated and manual testing |

## Conclusion

OWASP ZAP is a useful tool for learning and performing web application security testing. Its proxy, spider, passive scanning, and active scanning features help security testers understand and identify potential weaknesses in web applications.

**Next Learning Focus:** Web application vulnerability assessment and OWASP Top 10.
