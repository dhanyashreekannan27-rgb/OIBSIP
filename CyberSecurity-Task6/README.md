# Task 6: Patch Management

**Internship:** Oasis Infobyte  
**Track:** Cyber Security  
**Task Number:** 6  
**Project Title:** Patch Management and Its Importance in Cybersecurity  
**Prepared by:** Dhanyashree Kannan 
**Date:** 06 December 2026

---

## 1. Introduction to Patch Management

Patch management is the process of identifying, testing, installing, and monitoring software updates to fix security vulnerabilities, improve performance, and maintain system stability.

Software developers regularly release patches to correct errors and protect systems from cyberattacks. If these updates are not installed, attackers may exploit known vulnerabilities to gain unauthorised access, steal information, or damage systems.

Patch management is an important activity for individuals, companies, educational institutions, and government organisations.

### Objectives of Patch Management

- Fix security vulnerabilities in software.
- Protect systems from malware and cyberattacks.
- Improve software performance and stability.
- Reduce security risks.
- Maintain compliance with security standards.
- Protect confidential information.

## 2. What Are Patches and CVEs?

### 2.1 Patches

A patch is a software update released by a developer to fix problems in an existing application or operating system.

Patches may include:
- Security fixes.
- Bug fixes.
- Performance improvements.
- Compatibility updates.
- Stability improvements.

**Example:** Microsoft releases Windows security updates to fix vulnerabilities that could be exploited by attackers.

### 2.2 Common Vulnerabilities and Exposures (CVE)

CVE stands for Common Vulnerabilities and Exposures. It is a publicly available identification system used to assign unique identifiers to known cybersecurity vulnerabilities.

A CVE identifier generally follows this format:

`CVE-YEAR-NUMBER`

**Example:** CVE-2017-0144 identifies a vulnerability in Microsoft Windows SMBv1 that was exploited by the WannaCry ransomware attack.

CVE identifiers help security professionals identify, discuss, track, and manage known vulnerabilities.

### Difference Between Patch and CVE

| Patch | CVE |
|---|---|
| A software update that fixes a problem | An identifier assigned to a known vulnerability |
| Used to correct security weaknesses | Used to identify and track vulnerabilities |
| Released by software vendors | Coordinated through the CVE programme |
| Helps protect systems | Helps security teams understand the weakness |

## 3. Importance of Patch Management

Patch management plays an important role in protecting computer systems and organisational networks.

### 3.1 Prevents Cyberattacks

Unpatched systems may contain known security weaknesses. Attackers can exploit these weaknesses to gain access to systems.

### 3.2 Protects Sensitive Information

Security updates help protect personal information, financial records, passwords, and confidential business data.

### 3.3 Improves System Performance

Patches may fix software bugs and improve the stability and performance of applications.

### 3.4 Reduces Security Risks

Regular patching reduces the number of known vulnerabilities that attackers may exploit.

### 3.5 Supports Compliance

Many organisations must follow cybersecurity policies and industry regulations. Proper patch management helps maintain security compliance.

### 3.6 Reduces Financial Losses

Preventing security incidents can reduce expenses related to system recovery, legal consequences, business disruption, and data loss.

## 4. Real-World Examples of Security Incidents Involving Unpatched Systems

### Case Study 1: WannaCry Ransomware Attack (2017)

WannaCry was a worldwide ransomware attack that began in May 2017. It affected computers running vulnerable versions of Microsoft Windows.

The attack exploited a vulnerability in the Server Message Block version 1 (SMBv1) protocol.

The vulnerability was identified as:

**CVE-2017-0144**

Microsoft had released a security update, MS17-010, in March 2017 to address the relevant vulnerabilities. However, many systems had not installed the required updates.

WannaCry spread across vulnerable systems and encrypted files, demanding ransom payments from victims.

**Consequences:**
- Files became inaccessible due to encryption.
- Organisations experienced service disruptions.
- Healthcare and business operations were affected.
- Recovery and security expenses increased.
- Organisations faced data availability risks.

**Lessons Learned:**
- Install security updates as soon as practical.
- Disable outdated and unnecessary protocols.
- Maintain regular backups.
- Monitor systems for suspicious activity.
- Keep operating systems supported and updated.

### Case Study 2: Equifax Data Breach (2017)

Equifax, a major credit reporting company, experienced a significant data breach in 2017.

The incident involved an unpatched vulnerability in Apache Struts, a widely used web application framework.

The vulnerability was identified as:

**CVE-2017-5638**

A security update for the vulnerability had been released in March 2017. However, Equifax failed to patch the vulnerable application in time.

Attackers exploited the weakness and gained access to sensitive personal information.

**Consequences:**
- Personal information of millions of people was exposed.
- The incident caused major reputational damage.
- The company faced legal and financial consequences.
- Customer trust was affected.
- The incident highlighted weaknesses in vulnerability management.

**Lessons Learned:**
- Maintain an accurate inventory of software and applications.
- Prioritise critical security patches.
- Verify that patches are successfully installed.
- Perform regular vulnerability assessments.
- Establish clear responsibility for patch management.

## 5. Patch Management Lifecycle

Patch management follows a systematic lifecycle to ensure that updates are applied safely and effectively.

### Step 1: Identify Assets

Identify all computers, servers, operating systems, applications, and network devices used by the organisation.

### Step 2: Discover Vulnerabilities

Monitor vendor security advisories and vulnerability databases to identify software weaknesses and missing updates.

### Step 3: Prioritise Patches

Classify patches based on severity, business importance, exposure, and the likelihood of exploitation.

Critical vulnerabilities should receive immediate attention.

### Step 4: Test Patches

Test updates in a controlled environment before deploying them across the organisation. This helps identify compatibility issues.

### Step 5: Deploy Patches

Install approved patches on the affected systems according to the organisation's deployment schedule.

### Step 6: Verify Installation

Check whether patches have been successfully installed and whether the systems are functioning correctly.

### Step 7: Monitor and Document

Monitor systems after installation, record patch details, and maintain reports for future audits.

### Patch Management Lifecycle Diagram

```text
+----------------------+
|   Identify Assets    |
+----------------------+
           |
           v
+----------------------+
| Discover Vulnerabilities |
+----------------------+
           |
           v
+----------------------+
|  Prioritise Patches  |
+----------------------+
           |
           v
+----------------------+
|    Test Patches      |
+----------------------+
           |
           v
+----------------------+
|    Deploy Patches    |
+----------------------+
           |
           v
+----------------------+
|  Verify Installation |
+----------------------+
           |
           v
+----------------------+
| Monitor & Document   |
+----------------------+
           |
           v
      Repeat Cycle
```

## 6. Seven Best Practices for Effective Patch Management

### 1. Maintain an Asset Inventory

Maintain an updated list of all hardware, software, operating systems, and applications used by the organisation.

### 2. Regularly Check for Updates

Monitor official vendor websites and security advisories to identify newly released patches.

### 3. Prioritise Critical Vulnerabilities

Apply security updates based on severity, exposure, and known exploitation risks. Critical vulnerabilities should be addressed promptly.

### 4. Test Before Deployment

Test patches in a controlled environment to prevent compatibility issues and unexpected system failures.

### 5. Automate Patch Management Where Appropriate

Use trusted patch-management tools to identify missing updates, schedule deployments, and generate reports.

### 6. Maintain Backups

Create regular backups before major updates so that systems and important information can be restored if problems occur.

### 7. Monitor and Document Updates

Verify successful installation and maintain records of patch deployment, failures, and exceptions.

## 7. Challenges in Patch Management and Their Solutions

| Challenge | Explanation | Solution |
|---|---|---|
| Compatibility Issues | Updates may conflict with existing applications | Test patches before deployment |
| Downtime | Installing updates may interrupt services | Schedule maintenance during low-usage periods |
| Lack of Resources | Small teams may not have enough staff | Automate routine patching and prioritise critical systems |
| Outdated Systems | Older systems may no longer receive security updates | Upgrade to supported software |
| Missed Updates | Systems may remain unpatched | Use centralised monitoring and update reports |
| Large IT Infrastructure | Managing many devices is difficult | Maintain asset inventory and use patch-management tools |
| User Negligence | Users may postpone or ignore updates | Provide awareness training and enforce update policies |

## 8. Conclusion

Patch management is an essential part of cybersecurity. It helps organisations identify software vulnerabilities, install security updates, improve system performance, and reduce the risk of cyberattacks.

The WannaCry ransomware attack and Equifax data breach demonstrate the serious consequences that can occur when known vulnerabilities are not addressed in time.

An effective patch management process should include asset identification, vulnerability discovery, risk prioritisation, testing, deployment, verification, and continuous monitoring.

The three key takeaways are:

1. **Update Regularly:** Install security patches promptly to reduce exposure to known vulnerabilities.
2. **Prioritise Security:** Give immediate attention to critical and actively exploited vulnerabilities.
3. **Verify and Monitor:** Confirm successful patch installation and continuously monitor systems.

By following proper patch management practices, organisations can improve their security posture and protect important digital assets.

## 9. References

1. Microsoft Security Response Center, *Microsoft Security Bulletin MS17-010 – Critical*.  
   https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010

2. National Institute of Standards and Technology (NIST), *Guide to Enterprise Patch Management Planning: Preventive Maintenance for an Organization's Technology*, SP 800-40 Rev. 4.  
   https://csrc.nist.gov/pubs/sp/800/40/r4/final

3. National Vulnerability Database (NVD), *CVE-2017-0144*.  
   https://nvd.nist.gov/vuln/detail/CVE-2017-0144

4. National Vulnerability Database (NVD), *CVE-2017-5638*.  
   https://nvd.nist.gov/vuln/detail/CVE-2017-5638

5. U.S. Government Accountability Office (GAO), *Data Protection: Actions Taken by Equifax and Federal Agencies in Response to the 2017 Breach*, GAO-18-559.  
   https://www.gao.gov/products/gao-18-559

6. Cybersecurity and Infrastructure Security Agency (CISA), *Known Exploited Vulnerabilities Catalog*.  
   https://www.cisa.gov/known-exploited-vulnerabilities-catalog
