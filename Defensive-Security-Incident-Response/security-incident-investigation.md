
# Security Incident Investigation

## 1. Introduction

Security incident investigation is the process of analyzing security alerts, system logs, and network activities to determine whether a security incident has occurred.

The purpose is to identify suspicious behavior, understand its possible impact, and recommend appropriate response actions.

## 2. Investigation Scenario

**Incident Name:** Suspicious Account Login Activity

**Environment:** Simulated corporate network

**Incident Type:** Possible unauthorized account access

**Severity:** Medium (initial assessment)

**Objective:** Investigate suspicious authentication attempts and unusual outbound network activity.

## 3. Sample Security Logs

The following logs are simulated for educational purposes.

### Authentication Logs

```text
2026-12-10 09:00:10
USER=admin
SOURCE_IP=198.51.100.44
EVENT=LOGIN_FAILED

2026-12-10 09:00:15
USER=admin
SOURCE_IP=198.51.100.44
EVENT=LOGIN_FAILED

2026-12-10 09:00:20
USER=admin
SOURCE_IP=198.51.100.44
EVENT=LOGIN_FAILED

2026-12-10 09:01:05
USER=admin
SOURCE_IP=198.51.100.44
EVENT=LOGIN_SUCCESS
```

### Network Logs

```text
2026-12-10 09:03:10
SOURCE=INTERNAL_HOST
DESTINATION=203.0.113.25
PORT=443
ACTION=ALLOWED
```

### Note
The IP addresses above belong to documentation-only address ranges. They are not evidence of real malicious infrastructure.

## 4. Investigation Steps

### Step 1: Identify Suspicious Activity

Observations:
- Multiple failed login attempts.
- All attempts target the same administrative account.
- The same source IP appears repeatedly.
- A successful login follows the failed attempts.

Finding:
The authentication pattern may indicate a brute-force attempt or unauthorized account access.

### Step 2: Analyze Network Activity

Observation:
An outbound HTTPS connection was recorded shortly after the successful login.

Finding:
The connection requires investigation to determine whether it was legitimate or suspicious.

An HTTPS connection alone does not prove data exfiltration.

### Step 3: Identify Possible IOCs

| Indicator | Observation |
|---|---|
| Source IP | 198.51.100.44 |
| Target Account | admin |
| Authentication | Repeated failures followed by success |
| Destination IP | 203.0.113.25 |
| Destination Port | 443 |
| Activity | Outbound HTTPS connection |

### Step 4: Assess Potential Impact

Possible risks:
- Unauthorized account access.
- Exposure of sensitive information.
- Misuse of administrative privileges.
- Unauthorized network communication.

Further evidence is required to confirm compromise or determine actual impact.

## 5. Incident Response Recommendations

### Containment
- Verify the legitimacy of the successful login.
- Temporarily restrict the account if compromise is suspected.
- Block confirmed malicious sources according to organizational policy.
- Isolate an affected endpoint if evidence warrants it.

### Eradication
- Remove unauthorized access.
- Reset compromised credentials.
- Investigate and remove malicious files if identified.
- Patch any exploited vulnerabilities.

### Recovery
- Restore affected systems if necessary.
- Re-enable accounts after verification.
- Monitor authentication and network activity.

### Prevention
- Enable Multi-Factor Authentication (MFA).
- Implement account lockout policies.
- Use strong passwords.
- Monitor unusual login patterns.
- Apply least-privilege access.

## 6. Investigation Findings

The simulated investigation identified:
- Repeated failed authentication attempts.
- A successful login immediately afterward.
- An outbound HTTPS connection following authentication.

These observations indicate suspicious activity that requires additional investigation.

The available logs alone are insufficient to confirm a successful compromise or data exfiltration.

## Conclusion

This investigation demonstrated how authentication and network logs can be analyzed to identify suspicious activities, recognize potential indicators of compromise, assess risks, and recommend incident response actions.
