
# Threat Detection and Indicators of Compromise

## 1. Threat Detection

Threat detection is the process of identifying malicious activities, suspicious behavior, and potential security threats within systems and networks.

It helps organizations identify attacks before they cause significant damage.

## 2. Common Cyber Threats

- Malware infections.
- Phishing attacks.
- Brute-force login attempts.
- Unauthorized access.
- Ransomware.
- Data exfiltration.
- Suspicious network connections.

## 3. Indicators of Compromise (IOCs)

Indicators of Compromise are pieces of evidence that may suggest a system or network has been compromised.

### Common Types of IOCs

**IP Address**
An IP address associated with suspicious network activity.

**Domain Name**
A domain associated with phishing, malware distribution, or command-and-control activity.

**File Hash**
A unique hash value used to identify a file.

Examples:
- MD5
- SHA-1
- SHA-256

**File Path**
An unusual or suspicious file location.

**Unusual Login Activity**
Unexpected login attempts or access from unfamiliar locations.

**Network Traffic**
Unexpected outbound connections or unusual data transfers.

## 4. Threat Detection Techniques

- Signature-based detection.
- Behavior-based detection.
- Anomaly detection.
- Network traffic analysis.
- Log correlation.
- Threat intelligence.

## 5. Example Threat Detection Scenario

Scenario: Repeated failed login attempts.

Observations:
- Several failed login attempts were recorded.
- The attempts involved the same account.
- A successful login followed the failures.

Possible threat:
A brute-force attempt or unauthorized access.

Recommended actions:
- Verify the account owner.
- Check the source IP and device.
- Review authentication history.
- Check for suspicious account activity.
- Apply additional authentication controls.

## 6. False Positives and False Negatives

**False Positive:** A legitimate activity is incorrectly identified as malicious.

**False Negative:** A malicious activity is not detected by security monitoring systems.

Both can affect the effectiveness of threat detection.

## 7. Threat Intelligence

Threat intelligence is information about existing or emerging cyber threats that helps security teams understand and respond to attacks.

It may include:
- Malicious IP addresses.
- Phishing domains.
- Malware hashes.
- Attack techniques.
- Threat actor behavior.

## Conclusion

Threat detection and IOC analysis help security teams identify suspicious activities, investigate potential compromises, and improve security monitoring.
