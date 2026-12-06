# Common Network Security Threats
## Oasis Infobyte – Security Analyst Internship | Task 4

## 1. Introduction

Network security protects computers, servers, applications, and information while they communicate. Modern organisations depend on networks for communication, payments, cloud services, and customer records. Attackers may target the availability of services, intercept information, or impersonate trusted systems. Understanding common network threats helps administrators choose suitable safeguards, monitor suspicious activity, and prepare incident-response plans.

## 2. Denial-of-Service (DoS) and Distributed Denial-of-Service (DDoS)

### How the attack works

A Denial-of-Service (DoS) attack attempts to make a system or service unavailable to legitimate users by exhausting resources such as bandwidth, connection capacity, memory, or processing power. A Distributed Denial-of-Service (DDoS) attack has the same broad goal, but traffic comes from many devices or locations, often devices controlled as a botnet. Some attacks overwhelm network capacity; others target expensive application functions.

### Real-world example

In October 2016, the Mirai botnet was used in a major DDoS attack against DNS provider Dyn. The disruption affected access to a number of popular online services. The incident demonstrated how insecure internet-connected devices can be combined to generate large volumes of malicious traffic.

### Impact

- Websites and online services may become unavailable.
- Organisations may lose sales, productivity, and customer trust.
- Incident response and recovery can increase operating costs.
- Critical services may be disrupted if they depend on affected infrastructure.

### Mitigation strategies

1. **Use upstream DDoS protection:** Work with the internet service provider or a specialist mitigation service to filter attack traffic before it reaches the organisation.
2. **Use resilient infrastructure:** Apply suitable content delivery networks (CDNs), load balancing, scalable capacity, and redundant services where appropriate.
3. **Monitor and prepare:** Establish normal traffic baselines, configure alerts and rate limits, maintain a response plan, and test recovery procedures.

CISA and NCSC guidance emphasises preparation, monitoring, provider coordination, and tested response plans [1][2].

## 3. Man-in-the-Middle (MITM) Attacks

### How the attack works

A Man-in-the-Middle attack occurs when an attacker positions themselves between two communicating parties. The attacker may observe, relay, block, or modify information while each party believes it is communicating directly with the other. Techniques can include rogue Wi-Fi access points, address-resolution protocol (ARP) spoofing on a local network, or DNS manipulation.

Encryption helps protect information even when an attacker can observe network traffic. However, users may still be at risk if they ignore certificate warnings, install untrusted certificates, or use compromised devices or networks.

### Real-world example

In 2011, the DigiNotar certificate authority was compromised and fraudulent certificates were issued for trusted domains. The incident enabled attackers to impersonate websites to affected users, illustrating how failures in certificate trust can support interception and impersonation.

### Impact

- Login credentials or personal information may be exposed.
- Data may be modified while in transit.
- Users may be redirected to fraudulent websites.
- Confidentiality and trust in online services may be damaged.

### Mitigation strategies

1. **Use HTTPS and TLS correctly:** Ensure websites and applications use valid, up-to-date TLS certificates and redirect users to secure connections.
2. **Secure network access:** Use trusted Wi-Fi, WPA2/WPA3 security, strong router administration credentials, and network segmentation.
3. **Verify identity and warnings:** Do not bypass browser certificate warnings; use multi-factor authentication (MFA) to reduce the impact of stolen passwords.

## 4. IP Spoofing

### How the attack works

IP spoofing is the act of changing the source IP address in an IP packet so that it appears to come from another address. The displayed source address may be false. Spoofing can be used to hide the true origin of traffic, impersonate a trusted address in poorly protected systems, or support reflection and amplification DDoS attacks. A spoofed source address does not, by itself, mean the attacker can receive replies sent to that address.

### Real-world example

The 2018 GitHub DDoS incident used memcached servers to amplify traffic toward GitHub. Reflection and amplification attacks commonly rely on forged source addresses so that responses from third-party servers are directed at the victim. This demonstrates why networks should prevent packets with invalid source addresses from leaving their networks.

### Impact

- Attack traffic can be harder to trace accurately.
- Victims may receive large volumes of reflected responses.
- Trust-based network controls may be bypassed if they rely only on source IP addresses.
- Spoofing can complicate incident investigation.

### Mitigation strategies

1. **Apply source address validation:** Configure ingress and egress filtering so networks reject packets with source addresses that should not arrive from that interface.
2. **Use network-layer controls:** Apply access control lists (ACLs), firewalls, and unicast Reverse Path Forwarding (uRPF) where suitable.
3. **Reduce reflection risks:** Disable unnecessary open services and configure DNS, NTP, and other UDP services so they do not provide unauthorised amplification.

NIST SP 800-189 discusses source address validation, ACLs, and uRPF as protections against spoofing and related DDoS activity [3].

## 5. DNS Poisoning / DNS Spoofing

### How the attack works

The Domain Name System (DNS) translates domain names, such as `example.com`, into IP addresses. In DNS spoofing, an attacker provides false DNS information to redirect a user to an unintended address. DNS cache poisoning is a related technique in which false records are stored in a resolver's cache, potentially affecting later users until the record expires or the cache is cleared.

A user may type the correct website name but be directed to a malicious server. The fake website may attempt to steal credentials or deliver harmful content.

### Real-world example

The 2008 Kaminsky DNS cache-poisoning disclosure demonstrated serious weaknesses in common DNS resolver designs and led to widespread emergency patching and improvements such as source-port randomisation. It highlighted the importance of securing DNS resolvers and validating responses.

### Impact

- Users may be redirected to fraudulent websites.
- Credentials and sensitive information may be stolen.
- Malware may be delivered through malicious destinations.
- Multiple users of a poisoned resolver may be affected.

### Mitigation strategies

1. **Deploy DNSSEC validation:** DNS Security Extensions allow resolvers to validate digitally signed DNS data and help detect forged records.
2. **Keep DNS software updated:** Apply security patches and use modern resolver protections, including transaction-ID and source-port randomisation.
3. **Monitor DNS behaviour:** Use trusted resolvers, review unexpected DNS changes, and investigate suspicious domain-to-address mappings.

The Australian Cyber Security Centre explains DNS cache poisoning and recommends DNSSEC validation as an important defence [4].

## 6. Comparison of Network Security Threats

| Threat | Attack vector | Who is at risk? | Difficulty to execute | Ease of mitigation |
|---|---|---|---|---|
| DoS/DDoS | Excessive traffic or resource-intensive requests | Public websites, networks, online services | Medium to High; depends on scale and method | Medium; often requires provider support and preparation |
| MITM | Interception or manipulation of communication | Users on untrusted networks and organisations exchanging data | Medium; depends on network access and protections | Medium; TLS, secure Wi-Fi, and certificate validation help |
| IP spoofing | Forged source IP address in packets | Networks, servers, and DDoS targets | Low to Medium for packet forgery; impact depends on other weaknesses | Medium; filtering must be correctly deployed across networks |
| DNS poisoning/spoofing | Forged DNS responses or altered resolver cache | DNS resolver users and website visitors | Medium to High; modern resolver protections raise difficulty | Medium; DNSSEC, patching, and monitoring are important |

*Difficulty and mitigation ratings are general estimates. Actual risk depends on the target environment, attacker capability, and existing security controls.*

## 7. Conclusion: Three Key Takeaways for Network Administrators

1. **Protect availability:** Monitor network traffic, maintain capacity and redundancy, and prepare a tested DDoS response plan.
2. **Protect communication:** Use properly configured HTTPS/TLS, secure network access, and strong authentication to reduce interception risks.
3. **Protect network infrastructure:** Apply source-address filtering, maintain secure DNS resolvers, enable DNSSEC validation where possible, and keep systems patched.

No single control prevents every attack. Network administrators should combine technical safeguards, continuous monitoring, user awareness, and incident-response planning.

## 8. References

1. Cybersecurity and Infrastructure Security Agency (CISA), FBI, and MS-ISAC. *Understanding and Responding to Distributed Denial-of-Service Attacks*. https://www.cisa.gov/sites/default/files/publications/understanding-and-responding-to-ddos-attacks_508c.pdf
2. UK National Cyber Security Centre (NCSC). *Denial of Service (DoS) Guidance*. https://www.ncsc.gov.uk/collection/denial-service-dos-guidance-collection
3. National Institute of Standards and Technology (NIST). Sriram, K. and Montgomery, D. *Resilient Interdomain Traffic Exchange: BGP Security and DDoS Mitigation*, Special Publication 800-189. https://doi.org/10.6028/NIST.SP.800-189
4. Australian Cyber Security Centre. *Domain Name System security for domain resolvers*. https://www.cyber.gov.au/publication/domain-name-system-security-for-domain-resolvers
5. National Institute of Standards and Technology (NIST). *Open Issues in Secure DNS Deployment*. https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=902419

---
**Prepared for:** Oasis Infobyte – Security Analyst Internship  
**Task:** Task 4 – Research Report: Common Network Security Threats  
**Format:** Markdown (`.md`)
