
# Endpoint Security, Firewalls, and Access Control Lists

## 1. Endpoint Security

Endpoint security protects devices such as laptops, desktops, servers, and mobile devices from cyber threats.

### Common Endpoint Security Controls

- Antivirus software.
- Endpoint Detection and Response (EDR).
- Host-based firewalls.
- Disk encryption.
- Device access controls.
- Regular security updates.

## 2. Antivirus vs EDR

| Antivirus | EDR |
|---|---|
| Detects known malware | Monitors endpoint behavior |
| Uses signatures and other detection methods | Provides deeper activity visibility |
| Focuses on malware prevention and detection | Supports investigation and response |
| Offers basic protection | Offers advanced detection and response |

## 3. Firewall

A firewall is a security control that monitors and filters incoming and outgoing network traffic based on configured rules.

### Types of Firewalls

- Network firewall.
- Host-based firewall.
- Next-generation firewall.
- Cloud firewall.

### Firewall Functions

- Blocks unauthorized connections.
- Allows permitted traffic.
- Controls network access.
- Helps prevent unwanted communication.
- Records network activity.

## 4. Firewall Rule Examples

| Source | Destination | Port | Action |
|---|---|---|---|
| Trusted network | Web server | 443 | Allow |
| Untrusted network | Internal server | 22 | Deny |
| Authorized DNS server | DNS service | 53 | Allow |

These are illustrative rules; actual configurations depend on organizational requirements.

## 5. Access Control Lists (ACLs)

An Access Control List is a set of rules that determines which users, devices, or network traffic are permitted or denied access to a resource.

### ACL Types

**Standard ACL**
Filters network traffic primarily based on source IP addresses.

**Extended ACL**
Can filter traffic based on source IP, destination IP, protocol, and port information.

### Example ACL Policy

- Allow authorized users to access internal resources.
- Deny unauthorized network access.
- Restrict administrative services to trusted systems.
- Permit only required network services.

## 6. Principle of Least Privilege

The principle of least privilege means users and systems should receive only the permissions required to perform their tasks.

Benefits:
- Reduces unauthorized access.
- Limits potential damage.
- Improves account security.
- Reduces attack surfaces.

## 7. Security Best Practices

- Keep endpoint protection updated.
- Enable host-based firewalls.
- Use strong authentication.
- Apply least privilege.
- Review firewall rules regularly.
- Monitor endpoint alerts.
- Patch operating systems and applications.

## Conclusion

Endpoint security, firewalls, and ACLs are important defensive security controls that protect systems, manage network access, and reduce unauthorized activities.
