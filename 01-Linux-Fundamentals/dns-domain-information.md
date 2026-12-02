# Day 6 – DNS & Domain Information Gathering

On Day 6 of my Cybersecurity Internship, I learned about the Domain Name System (DNS) and domain information gathering techniques.

I explored how DNS translates domain names into IP addresses and how different DNS records help identify information about a domain.

### Key Learnings

- **DNS:** Understood how domain names are translated into IP addresses.
- **A Record:** Learned how a domain maps to an IPv4 address.
- **AAAA Record:** Understood how a domain maps to an IPv6 address.
- **MX Record:** Learned how to identify mail servers associated with a domain.
- **NS Record:** Explored how to identify domain name servers.
- **TXT Record:** Understood how text-based DNS information is stored.
- **CNAME Record:** Learned how domain aliases work.
- **WHOIS:** Explored publicly available domain registration information.
- **DNS Enumeration:** Understood how DNS records help during reconnaissance.

### Commands Practised

```bash
nslookup example.com

dig example.com A

dig example.com MX

dig example.com NS

dig example.com TXT

dig www.example.com CNAME

whois example.com
```

### Tools Used

- Kali Linux
- nslookup
- dig
- WHOIS

### Practical Experience

Practised DNS queries and explored different DNS record types using Kali Linux. Learned how to retrieve domain-related information and understand the role of DNS in reconnaissance.

### Outcome

Gained practical knowledge of DNS resolution, domain information gathering, and DNS enumeration techniques used in cybersecurity reconnaissance.
