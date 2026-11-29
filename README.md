# Trezor Data Breach via ShipMonk — Third-Party Supply Chain Attack

A cybersecurity case study analyzing the **August 2026 Trezor customer data breach involving ShipMonk**, a third-party logistics provider.

The case demonstrates how a vulnerability in a third-party technology provider can expose customer information across organizations within a broader software and supply-chain ecosystem.

## 📌 Overview

Trezor is a hardware wallet manufacturer that develops physical devices designed to protect cryptocurrency private keys.

In August 2026, Trezor disclosed a customer data exposure resulting from unauthorized access to systems operated by **ShipMonk**, its third-party shipping and logistics provider.

The exposed information included customer names, email addresses, phone numbers, and shipping addresses. Trezor initially reported **13,689 affected customers**, before later identifying approximately **67,000 additional U.S. customer records**, bringing the total to **80,689 affected customers**.

Importantly, Trezor stated that its own systems and hardware wallets were **not compromised**. However, the exposed customer information created additional risks, particularly phishing and social-engineering attacks targeting affected customers.

---

## 🎯 Case Study Objectives

This case study examines:

- How the third-party compromise occurred
- The role of ShipMonk in Trezor's supply chain
- The underlying Metabase SQL injection vulnerability
- The customer data exposed during the incident
- The broader security impact of third-party dependencies
- Post-breach activity and phishing risks
- Trezor's response and security improvements
- Threat actor attribution and what remains unconfirmed
- Key cybersecurity lessons from the incident

---

## 🔍 Attack Overview

According to the sources analyzed in this case study, attackers exploited a **critical SQL injection zero-day vulnerability in Metabase**, a third-party business intelligence and analytics platform used by ShipMonk.

The vulnerability allowed unauthenticated remote attackers to obtain administrator-level access to affected Metabase instances, potentially enabling unauthorized access to connected databases and data exfiltration.

### Attack Chain

```text
Third-Party Metabase Vulnerability
                ↓
      ShipMonk Metabase Instance
                ↓
       Unauthorized Access
                ↓
       Database Access
                ↓
        Customer Data Theft
                ↓
     Trezor Customer Exposure
                ↓
 Phishing / Social Engineering Risk
```

---

## 📊 Impact

The incident affected customer information associated with Trezor orders processed through ShipMonk.

### Initially reported

- **11,742 customers** — full data exposure
- **1,947 customers** — partial data exposure
- **13,689 customers** — initial total

### Later identified

- Approximately **67,000 additional U.S. customers**
- Records dated from **November 2019 to August 2021**
- The additional records included names, email addresses, phone numbers, shipping addresses, and order numbers

### Updated total

**80,689 affected customers**

---

## ⚠️ Security Risks

Although Trezor's own systems and wallet devices were not compromised, the exposed customer information created secondary security risks.

Potential risks included:

- Targeted phishing
- Social engineering
- Fake Trezor support communications
- Fake delivery or shipping notifications
- Attempts to obtain cryptocurrency wallet recovery information

Trezor specifically warned affected customers about the possibility of more sophisticated phishing attempts.

---

## 👤 Threat Actor Attribution

Independent reporting by **BleepingComputer** attributed extortion emails received by ShipMonk to **ShinyHunters**.

However, this attribution was **not officially confirmed by Trezor or ShipMonk**. Therefore, this case study distinguishes between independently reported attribution and officially confirmed information.

---

## 🛡️ Trezor's Response

Following the incident, Trezor:

- Notified affected customers
- Warned customers about phishing and social-engineering risks
- Introduced **Anonymous Pickup**
- Reduced customer order data retention from **90 days to 45 days**
- Continued working toward further reducing data retention
- Planned expansion of Anonymous Pickup to the United States

---

## 🔗 Supply Chain Security Lesson

The incident demonstrates an important cybersecurity principle:

> **Securing an organization's own infrastructure is not enough when sensitive data is shared with third-party providers.**

Trezor's customer data was exposed through a logistics partner rather than through a compromise of Trezor's own wallet infrastructure.

The case also highlights the importance of:

- Third-party risk management
- Vendor security assessments
- Data minimization
- Data retention controls
- Verification of deletion policies
- Supply-chain security monitoring
- Customer security awareness

The case is particularly notable because approximately **67,000 older customer records** were later identified in ShipMonk's systems despite previous deletion assurances.

---

## 📚 Full Case Study

The complete analysis, including screenshots, source evidence, incident timeline, impact analysis, threat-actor discussion, company response, conclusion, and references is available in the PDF:

**[📄 Read the Full Case Study](./Trezor-ShipMonk-Supply-Chain-Case-Study.pdf.pdf)**

---

## 🧠 Key Takeaways

1. Third-party vendors can become a major attack surface.
2. A vulnerability in one technology provider can affect multiple organizations.
3. Customer data exposure can create risks even when core systems remain secure.
4. Data minimization and retention policies are important security controls.
5. Vendor deletion assurances should be independently verified.
6. Threat-actor attribution should clearly distinguish confirmed facts from independent reporting.
7. Breach response should address both the technical incident and secondary phishing/social-engineering risks.

---

## 📖 Sources

- **Trezor** — Recent Customer Data Exposed in Shipping Provider Incident
- **Trezor** — Anonymous Delivery Initiative Announcement
- **BleepingComputer** — Trezor Discloses Data Breach Affecting Nearly 14,000 Customers
- **Metabase** — SQL Injection Using an Unauthenticated Endpoint Leading to Admin Access

Full references and source URLs are included in the case study PDF.

---

## 👨‍💻 Author

**Arman Haider**

Cybersecurity | OSINT | Network Reconnaissance | Linux | Security Research

---

### Disclaimer

This repository is an educational cybersecurity research project. The case study is based on publicly available information and distinguishes, where applicable, between officially confirmed information and independently reported claims.
