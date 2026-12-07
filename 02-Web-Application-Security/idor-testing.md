# IDOR (Insecure Direct Object Reference) Testing

## 1. Objective

To understand Insecure Direct Object Reference (IDOR), investigate object-level access control, and observe how a web application handles requests for user-specific resources.

## 2. Lab Environment

- Operating System: Kali Linux
- Target Application: OWASP Juice Shop
- Browser: Mozilla Firefox
- Security Tool: Burp Suite
- Testing Environment: Local authorized lab

## 3. What is IDOR?

IDOR is an access control vulnerability that occurs when an application allows users to access resources belonging to other users by manipulating an object identifier without properly checking authorization.

Examples of resources that may be affected:
- User profiles
- Shopping baskets
- Orders
- Personal documents
- Account information

## 4. Practical Testing

I investigated basket access control in the local OWASP Juice Shop environment.

### Step 1: Inspecting the Basket Request

I intercepted the following request using Burp Suite:

```http
GET /rest/basket/6 HTTP/1.1
Host: juice.local:3000
```

The request accessed a basket using its identifier.

### Step 2: Testing Another Basket Identifier

I modified the basket identifier in the request and examined the server response.

Example:

```http
GET /rest/basket/7 HTTP/1.1
Host: juice.local:3000
```

### Step 3: Analyzing the Response

The modified request returned:

- HTTP Status Code: `200 OK`
- Response contained basket information.
- The returned basket data included a user identifier.

I compared the response with the basket information observed while logged in as the second test account.

## 5. Security Observation

The application returned basket information when a different basket identifier was requested.

This raised a potential IDOR / Broken Access Control concern because access to an object should be checked against the authenticated user's permissions.

A successful HTTP response alone does not prove unauthorized disclosure; the returned data must be compared against the permissions and ownership of the test accounts.

## 6. Security Impact

If an application does not enforce object-level authorization, an attacker may potentially:
- Access another user's basket information.
- View information belonging to other accounts.
- Manipulate resources they do not own.
- Access sensitive user-specific data.

The actual impact depends on the data exposed and the operations allowed.

## 7. Recommended Mitigations

- Implement server-side authorization checks.
- Verify resource ownership for every request.
- Do not rely only on object identifiers.
- Apply access control checks to all API endpoints.
- Use automated authorization tests.
- Return `403 Forbidden` or an appropriate response when access is denied.

## 8. Key Learnings

- Understood IDOR and Broken Access Control.
- Learned how object identifiers are used in API requests.
- Practiced modifying request parameters using Burp Suite.
- Compared responses from two authorized test accounts.
- Understood the importance of server-side authorization.

## 9. Conclusion

This practical exercise helped me understand how IDOR vulnerabilities can occur when applications fail to enforce proper object-level authorization.

I gained hands-on experience inspecting API requests and evaluating access control behavior in an authorized local OWASP Juice Shop environment.

**Environment:** Authorized local OWASP Juice Shop lab.
