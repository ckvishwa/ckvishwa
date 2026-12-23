<img src="assets/banner.svg" alt="Vishva Teja Chikoti. Security Analyst. Detection engineering, application security and test automation. CompTIA Security+, M.S. Cybersecurity and Networks, New Haven, CT." width="100%">

<p align="center">
<a href="https://system-vishva.vercel.app"><img src="assets/btn-portfolio.svg" alt="Portfolio" height="40"></a>
<a href="https://system-vishva.vercel.app/resume.pdf"><img src="assets/btn-resume.svg" alt="Resume" height="40"></a>
<a href="https://linkedin.com/in/vishvack"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="40"></a>
<a href="mailto:vishvatejack@gmail.com"><img src="assets/btn-email.svg" alt="Email" height="40"></a>
</p>

I investigate security alerts at work, and I build detections and test automation in my own projects. I came to security from QA, so I test my detections the way I used to test software: prove that they fire, find out what else they match, and write down what they miss.

**Open to:** SOC / Security Analyst · Detection Engineer · Threat Analyst · SDET / QA Automation

<img src="assets/numbers.svg" alt="Project results. SOC lab: 8 Splunk detections and 19 ATT&CK techniques. MalTrace: F1 of 0.975 on malware families it had not seen, and 0 false positives on 75 benign tools. QualityMesh: 580 tests passing." width="100%">

## 💼 Experience

### Security Analyst · PROCAREER Inc.
*Apr 2026 to present · Remote*

- Investigate escalated identity, email and endpoint alerts with Microsoft Sentinel (KQL), Microsoft Defender, Entra ID and Exchange Online.
- Tune detections mapped to MITRE ATT&CK techniques to reduce false positives.
- Practice threat hunting in sandbox environments and use Nessus for vulnerability scanning.

### Programmer Analyst, QA Automation and Security Testing · Cognizant
*Jan 2022 to Jul 2023 · Hyderabad, India*

- Automated regression suites in Selenium (Java) and Playwright for airline and travel booking platforms, on a QA team covering 15+ applications.
- Wrote Python API tests, checked services with Postman and data with SQL, and supported UAT. Suites ran in Jenkins and GitHub Actions.
- Moved to security testing in October 2022: separated OWASP ZAP false positives from real findings, and found an IDOR with Burp Suite, then verified the fix.

## 🛠️ Tools

**Security operations, at work**

<img src="assets/sentinel.svg" alt="Microsoft Sentinel" height="32">
<img src="assets/kql.svg" alt="KQL" height="32">
<img src="assets/defender.svg" alt="Microsoft Defender" height="32">
<img src="assets/entra.svg" alt="Entra ID" height="32">
<img src="assets/nessus.svg" alt="Nessus" height="32">

**Detection engineering, in projects**

<img src="assets/splunk.svg" alt="Splunk (lab)" height="32">
<img src="assets/sysmon.svg" alt="Sysmon (lab)" height="32">
<img src="assets/attack.svg" alt="MITRE ATT&amp;CK" height="32">
<img src="assets/kali.svg" alt="Kali Linux (lab)" height="32">

**Application security**

<img src="assets/burp.svg" alt="Burp Suite" height="32">
<img src="assets/zap.svg" alt="OWASP ZAP" height="32">

**Test automation**

<img src="assets/selenium.svg" alt="Selenium" height="32">
<img src="assets/playwright.svg" alt="Playwright" height="32">
<img src="assets/postman.svg" alt="Postman" height="32">
<img src="assets/pytest.svg" alt="pytest" height="32">
<img src="assets/junit.svg" alt="JUnit 5" height="32">
<img src="assets/testcontainers.svg" alt="Testcontainers" height="32">
<img src="assets/jenkins.svg" alt="Jenkins" height="32">
<img src="assets/actions.svg" alt="GitHub Actions" height="32">

**Code and platforms**

<img src="assets/python.svg" alt="Python" height="32">
<img src="assets/java.svg" alt="Java" height="32">
<img src="assets/sql.svg" alt="SQL" height="32">
<img src="assets/spring.svg" alt="Spring Boot" height="32">
<img src="assets/pydantic.svg" alt="Pydantic v2" height="32">
<img src="assets/sklearn.svg" alt="scikit-learn" height="32">
<img src="assets/flask.svg" alt="Flask" height="32">
<img src="assets/docker.svg" alt="Docker" height="32">
<img src="assets/git.svg" alt="Git" height="32">

## 🚀 Projects

### 🛡️ [Enterprise SOC Detection Lab](https://github.com/ckvishwa/soc-analyst-portfolio)
An Active Directory lab on three virtual machines. I attack it from Kali, detect the activity in Splunk, then investigate it as an analyst would.

- **[8 Splunk detections](https://github.com/ckvishwa/soc-analyst-portfolio/tree/main/detections)** and **[6 investigation reports](https://github.com/ckvishwa/soc-analyst-portfolio/tree/main/investigation-reports)**, covering 19 ATT&CK techniques across the lab.
- The first PowerShell detection also matched Splunk's own forwarder. I baselined it, narrowed it and validated it again.

`Splunk` `Sysmon` `Active Directory` `Windows Server` `Kali Linux`

### 🧬 [MalTrace](https://github.com/ckvishwa/Maltrace)
Classifies malware by what it does in a sandbox, explains each verdict with SHAP and maps the behavior to ATT&CK.

- **[F1 0.975 ± 0.008](https://github.com/ckvishwa/Maltrace/blob/main/docs/family_holdout_results.json)** in cross-validation across 64 malware families, where each test fold contains only families the model has not seen.
- **[0 false positives on 75 benign Windows tools](https://github.com/ckvishwa/Maltrace/blob/main/docs/benign_torture_results.json)** in a separate test.
- [Read the article on Medium](https://medium.com/@vishvatejack/building-maltrace-a-behavioral-malware-analysis-pipeline-with-explainable-ai-4b34db31ad21).

`Python` `CAPEv2` `Random Forest` `SHAP` `Flask`

### ⚙️ [QualityMesh](https://github.com/ckvishwa/QualityMesh)
[![CI](https://github.com/ckvishwa/QualityMesh/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/ckvishwa/QualityMesh/actions/workflows/validate.yml)

Checks that a release has the evidence it needs. Missing or mismatched evidence is never treated as a pass.

- **580 tests**, with **99.49% coverage** on the evidence engine.
- Runs the secret scanner itself, then confirms that the bytes being committed are the bytes that were scanned.

`Python` `Pydantic v2` `pytest` `JUnit XML`

### ☁️ [CloudShield](https://github.com/ckvishwa/Cloudshield)
[![CI](https://github.com/ckvishwa/Cloudshield/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ckvishwa/Cloudshield/actions/workflows/ci.yml)

Runs detection rules against GCP IAM and Kubernetes audit logs, fully offline.

- **8 YAML rules** tested against 155 labelled events, mostly synthetic, with **684 tests** in CI.
- Rejects oversized, deeply nested and malformed log files with a handled error.

`Python` `GCP audit logs` `Kubernetes audit logs`

### 📦 [FulfillX](https://github.com/ckvishwa/fulfillx-enterprise-quality-platform)
[![CI](https://github.com/ckvishwa/fulfillx-enterprise-quality-platform/actions/workflows/pr.yml/badge.svg?branch=main)](https://github.com/ckvishwa/fulfillx-enterprise-quality-platform/actions/workflows/pr.yml)

Java services for sign-in and inventory, built to test what happens when many requests arrive at once. The order API is still planned.

- **61 tests** in CI, with integration tests against real PostgreSQL. They show that concurrent reservations never oversell stock.

`Java 21` `Spring Boot` `PostgreSQL` `Testcontainers`

### 🔐 [Access Risk Analyzer](https://github.com/ckvishwa/access-risk-analyzer)
[![CI](https://github.com/ckvishwa/access-risk-analyzer/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ckvishwa/access-risk-analyzer/actions/workflows/ci.yml)

Models cloud permissions as a graph and finds the easiest path from each identity to full admin. It uses synthetic data only.

- Covers **11 escalation techniques**, and shows which unused permissions to remove first.

`Python` `NetworkX` `MITRE ATT&CK`

### 🤖 [REVA](https://github.com/ckvishwa/Reva)
A private, local-first personal assistant for Windows and Android. Pre-release and in active development.

`Rust` `Python` `Kotlin` `WinUI 3`

<details>
<summary><b>🔍 Security flaws I found and fixed in my own projects</b></summary>
<br>

| Project | What was wrong | What changed |
|---|---|---|
| [QualityMesh](https://github.com/ckvishwa/QualityMesh/pull/1) | A caller could claim a secret scan that never ran | The tool runs the scanner itself and checks the staged files before committing |
| [CloudShield](https://github.com/ckvishwa/Cloudshield/pull/1) | The event limit applied only after parsing, and deeply nested JSON crashed it | The limit applies while parsing, and hostile nesting is a handled error |
| [Access Risk Analyzer](https://github.com/ckvishwa/access-risk-analyzer/pull/1) | A mistyped group name could hide an admin grant | Unknown references and malformed rules now stop the analysis |
| [FulfillX](https://github.com/ckvishwa/fulfillx-enterprise-quality-platform/pull/3) | Any signed-in user could release another customer's reservation | Only operators and admins can create or release reservations |

</details>

## 🎓 Education and certification

- **CompTIA Security+** · Oct 2026
- **M.S. Cybersecurity & Networks** · University of New Haven, 2025
- **B.Tech Computer Science** · Malla Reddy College of Engineering & Technology, 2022

<sub>The projects are personal lab work, not production systems. Each project's README states its limits.</sub>
