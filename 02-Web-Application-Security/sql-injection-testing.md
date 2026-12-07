# SQL Injection Testing

## 1. Objective

To understand SQL Injection (SQLi), learn how unsafe input handling can affect databases, and observe how a web application responds to SQL-like input during authorized security testing.

## 2. Lab Environment

- Operating System: Kali Linux
- Target Application: OWASP Juice Shop
- Browser: Mozilla Firefox
- Security Tool: Burp Suite
- Testing Environment: Local authorized lab

## 3. What is SQL Injection?

SQL Injection is a web application vulnerability that occurs when untrusted user input is incorrectly included in database queries.

An attacker may attempt to manipulate database queries through specially crafted input.

Potential consequences include:
- Unauthorized access to information
- Authentication bypass
- Modification of database records
- Exposure of sensitive data

## 4. Understanding SQL Injection

Consider a simplified SQL query:

```sql
SELECT * FROM users
WHERE email = 'user@example.com'
AND password = 'password';
```

If an application directly combines untrusted input with SQL statements, an attacker may attempt to change the query's intended logic.

### Boolean-Based SQL Injection Concept

SQL conditions can evaluate to TRUE or FALSE.

Examples:

```sql
1=1
```

This condition evaluates to TRUE.

```sql
1=2
```

This condition evaluates to FALSE.

Understanding these conditions helps explain how Boolean-based SQL injection testing works.

## 5. Practical Login Testing

I inspected the login request using Burp Suite.

**Endpoint:**

`POST /rest/user/login`

I examined how the application handled SQL-like input in the email field.

### Test Input

```text
' OR '1'='1
```

### Observed Result

- HTTP Status Code: `401 Unauthorized`
- Response: `Invalid email or password`

### Observation

The application rejected the tested login attempt.

This single test does not establish whether the application is vulnerable or secure against SQL Injection. Further controlled testing and code-level analysis would be required.

## 6. Prevention Techniques

Developers can reduce SQL Injection risks by:

- Using parameterized queries.
- Implementing prepared statements.
- Validating input appropriately.
- Avoiding unsafe SQL query concatenation.
- Applying least-privilege database permissions.
- Handling database errors securely.
- Performing regular security testing.

### Example: Parameterized Query

```python
cursor.execute(
    "SELECT * FROM users WHERE email = ?",
    (email,)
)
```

Parameterized queries separate user input from SQL query structure.

## 7. Key Learnings

- Understood the fundamentals of SQL Injection.
- Learned how SQL conditions evaluate to TRUE or FALSE.
- Inspected login requests using Burp Suite.
- Tested SQL-like input in a local application.
- Observed an HTTP 401 response.
- Learned how parameterized queries help prevent SQL Injection.

## 8. Conclusion

This exercise improved my understanding of SQL Injection concepts and secure database interaction.

I gained practical experience inspecting authentication requests and observing application responses to SQL-like input in an authorized local OWASP Juice Shop environment.

**Environment:** Authorized local OWASP Juice Shop lab.
