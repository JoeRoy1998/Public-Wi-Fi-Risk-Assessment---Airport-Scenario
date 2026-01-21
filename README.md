# Public Wi-Fi Risk Assessment – Large International Airport

## Project Overview
This project presents a security risk assessment of a public Wi-Fi network deployed within a large international airport. Public wireless networks are designed for convenience and accessibility, but they also introduce significant security risks due to their open nature and high volume of transient users.

The purpose of this assessment is to identify realistic threats, analyze vulnerabilities, evaluate potential risks, and propose mitigation strategies that reduce the likelihood and impact of security incidents affecting passengers, employees, and airport operations.

---

## Scope & Assumptions
- The assessment focuses on the **public Wi-Fi network** provided to travelers.
- Internal airport systems (e.g., flight operations, baggage handling, security systems) are considered **potentially reachable** if network segmentation is weak.
- The airport is assumed to be a **large international facility** with high daily passenger traffic.
- This is a **theoretical risk assessment**, not a penetration test or audit.

---

## Assets Identified

### Information Assets
- Passenger personally identifiable information (PII)
- Employee credentials and access accounts
- Financial and transactional data
- Proprietary airport operational data

### Systems & Applications
- Public Wi-Fi infrastructure
- Flight scheduling and information systems
- Baggage handling and tracking systems
- Public announcement (PA) systems
- CCTV and monitoring systems

### Infrastructure & Physical Assets
- Wireless access points
- Security checkpoints and scanning equipment
- IoT devices (displays, cameras, sensors, kiosks)

### Personnel
- Airport employees and contractors
- TSA and security staff
- Travelers and guests using public Wi-Fi

---

## Threat Analysis

### Malicious Attackers
Threat actors may range from individual opportunistic attackers to organized groups seeking disruption, financial gain, or data theft. Attacks could include DoS/DDoS attempts, unauthorized system access, or manipulation of public-facing systems.

### Rogue Access Points
Attackers may deploy rogue wireless access points that mimic legitimate airport Wi-Fi networks, tricking users into connecting and unknowingly exposing sensitive information.

### Eavesdropping & Man-in-the-Middle Attacks
Unsecured or improperly encrypted wireless connections can allow attackers to intercept network traffic, capture credentials, or alter communications.

### Malware
Malicious software may be introduced to user devices through insecure connections, rogue access points, or compromised downloads, leading to data exfiltration, ransomware infections, or further network compromise.

---

## Vulnerability Assessment

### Network Configuration Weaknesses
Improperly segmented or misconfigured networks can allow attackers to move laterally from public Wi-Fi into internal systems.

### User Behavior
Travelers and employees may unknowingly connect to insecure networks, reuse weak passwords, or ignore security warnings, increasing exposure to attacks.

### Device & Endpoint Weaknesses
Personal devices, IoT systems, and improperly secured endpoints can serve as entry points for attackers.

### Monitoring & Detection Gaps
Insufficient logging, alerting, or traffic monitoring may allow attackers to remain undetected for extended periods.

---

## Risk Analysis

### Data Breach
Exploitation of vulnerabilities could expose passenger PII, employee credentials, or proprietary airport data, potentially violating regulations such as GDPR, PCI DSS, DOT, or CCPA.

### Operational Disruption
Compromised systems could affect flight schedules, baggage handling, PA systems, or security operations, resulting in delays and safety concerns.

### Financial Loss
Stolen financial information, fraud, regulatory fines, and recovery costs present significant economic risks.

### Account Compromise
User credentials intercepted over insecure networks could lead to unauthorized access to personal or corporate accounts.

### Reputational Damage
Security incidents may erode public trust, causing travelers to avoid the airport and damaging relationships with partners and regulators.

### Security & Safety Impact
Given the critical nature of airport operations, security failures could have profound safety implications for passengers and staff.

---

## Mitigation Strategies

- Network segmentation, separating public Wi-Fi from internal systems
- Secure configuration of wireless networks and access controls
- Rogue access point detection and wireless monitoring
- Endpoint and IoT device hardening
- Identity and access management (IAM) enforcement
- Centralized logging, monitoring, and incident response planning
- Security awareness training for employees

---

## Key Takeaways
Public Wi-Fi networks in high-traffic environments such as airports present a broad attack surface. By understanding how threats, vulnerabilities, and risks intersect, organizations can implement layered security controls that significantly reduce the likelihood and impact of security incidents.

---

## Disclaimer
This project is for educational and portfolio purposes only. It does not represent a real-world audit, penetration test, or security assessment of any specific airport.
