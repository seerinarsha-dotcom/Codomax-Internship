
# SIEM and Log Monitoring

## 1. What is SIEM?

SIEM stands for Security Information and Event Management.

It is a security solution that collects, analyzes, and correlates log data from multiple sources to identify suspicious activities and potential security incidents.

## 2. Functions of SIEM

- Collects logs from different systems.
- Monitors security events.
- Detects suspicious activities.
- Correlates related events.
- Generates security alerts.
- Supports incident investigation.
- Provides security reports.

## 3. Common SIEM Tools

### Splunk
Used for searching, monitoring, and analyzing machine-generated data.

### Microsoft Sentinel
A cloud-based SIEM and security analytics platform.

### IBM QRadar
Used for security event monitoring and threat detection.

### Elastic Security
Provides security monitoring, detection, and investigation capabilities.

## 4. What are Security Logs?

Security logs are records of activities performed on a computer system, application, or network.

### Common Types of Logs

**Authentication Logs**
- Successful login attempts.
- Failed login attempts.
- Account lockouts.

**System Logs**
- System startup and shutdown.
- Service activities.
- Operating system errors.

**Firewall Logs**
- Allowed network connections.
- Blocked network connections.
- Suspicious traffic.

**Application Logs**
- Application errors.
- User activities.
- Access attempts.

## 5. Event Correlation

Event correlation is the process of connecting multiple security events to identify suspicious patterns.

Example:

1. Multiple failed login attempts occur.
2. A successful login follows.
3. The account accesses an unusual resource.
4. An unusual outbound connection is observed.

Individually, these events may not prove an attack. Together, they may indicate a possible account compromise and require investigation.

## 6. Example Log Analysis

Sample authentication logs:

```text
2026-12-10 09:00:10 USER=admin EVENT=LOGIN_FAILED
2026-12-10 09:00:15 USER=admin EVENT=LOGIN_FAILED
2026-12-10 09:00:20 USER=admin EVENT=LOGIN_FAILED
2026-12-10 09:01:05 USER=admin EVENT=LOGIN_SUCCESS
```

### Observations
- Three failed login attempts occurred.
- A successful login followed shortly afterward.
- The activity requires further investigation.
- The source IP, device, and user identity should be verified.

## 7. Importance of Log Monitoring

- Detects suspicious activities.
- Helps identify unauthorized access.
- Supports forensic investigations.
- Improves security visibility.
- Helps identify attack patterns.

## Conclusion

SIEM and log monitoring help security teams detect, investigate, and respond to potential security threats by analyzing events from multiple sources.
