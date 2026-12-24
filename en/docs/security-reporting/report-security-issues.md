---
title: Report Security Issues
category: security-reporting
version: 4.0
---

# Report Security Issues

<p class="doc-info">Version: 4.0</p>
___

Choreo Labs welcomes responsible disclosure of security vulnerabilities affecting its products, services, and open-source projects, including self-hosted, SaaS, and hybrid offerings.

We encourage security researchers and community members to report verified security vulnerabilities through the confidential reporting channels documented on this page.

Eligible findings may qualify for monetary rewards and recognition through the Choreo Labs Security [Reward and Acknowledgement Program](#rewards).

For information on how we assess, prioritize, remediate, and disclose security vulnerabilities, refer to our [Vulnerability Management Process]({{#base_path#}}/security-processes/vulnerability-management-process/).

## Before reporting

Complete the following checks before submitting a security vulnerability report, where applicable to the affected product or service.

1. **Check for known vulnerabilities.** Review the [Security Advisories]({{#base_path#}}/security-announcements/security-advisories/), [Cloud Security Bulletins]({{#base_path#}}/security-announcements/cloud-security-bulletins/), and [CVE Justifications]({{#base_path#}}/security-announcements/cve-justifications/) for previously disclosed or assessed vulnerabilities. If an existing advisory addresses the issue, verify whether the vulnerability remains reproducible after applying the recommended remediation. If it does, include the relevant advisory ID in your report.

2. **Test against a current version.** For downloadable products and components, use the latest released version available from [Choreo Labs Products](https://choreolabs.com/products/downloads/). If you have a Choreo Labs subscription, apply the latest applicable security updates before testing. For SaaS offerings, test against the currently available service. Findings affecting earlier product versions should, wherever possible, be verified against the latest released version before reporting.

3. **Verify security configurations.** Where applicable, follow the [Security Guidelines for Production Deployment]({{#base_path#}}/security-guidelines/security-guidelines-for-production-deployment/) for the product or component being tested. Findings arising solely from deployment configurations that do not follow the documented security guidelines are not considered product vulnerabilities.

4. **Check the scope.** Review the [Rules](#rules) before conducting security testing. If you wish to have your finding considered for a reward, review the [Products and services in scope](#products-services-in-scope) and [Non-qualifying findings](#non-qualifying-findings).

5. **Validate the vulnerability.** Reproduce the vulnerability against a running product or service within the permitted testing boundaries. Demonstrate its security impact and provide a working proof of concept, proof-of-concept video, or clear and reproducible steps to demonstrate the vulnerability. Reports without sufficient evidence to reproduce the vulnerability and assess its security impact will not be accepted.

Do not submit raw scanner outputs, lists of CVE IDs, or lists of outdated dependencies. Each finding must be independently validated, with evidence demonstrating its exploitability and security impact within the affected product or service.

Choreo Labs product and service subscribers (customers) requiring security scan report analysis should submit their reports through the Support Portal, as described in [Customer Scan Report Submissions]({{#base_path#}}/security-processes/vulnerability-management-process/#customer-scan-report-submissions).

<a id="submitting-the-report"></a>

## Where to report

### Security mailing lists

Security researchers and community members should report security vulnerabilities through the following confidential reporting channels.

| Scope | Email address |
| --- | --- |
| Security vulnerabilities affecting Choreo Labs-managed cloud services, including SaaS and managed components of hybrid offerings | [cloud-security@choreolabs.com](mailto:cloud-security@choreolabs.com) |
| Security vulnerabilities affecting self-hosted products, independently deployable components, open-source projects, and other security concerns relevant to Choreo Labs | [security@choreolabs.com](mailto:security@choreolabs.com) |

If you are unsure which reporting channel applies, submit your report to [security@choreolabs.com](mailto:security@choreolabs.com).

!!! warning
    Do not disclose security vulnerabilities through public GitHub issues, discussions, pull requests, forums, blogs, social media, or other public channels.

    Submit vulnerability reports through the confidential reporting channels documented on this page. If a GitHub repository provides a private vulnerability reporting mechanism, use it only where explicitly authorized by Choreo Labs.

    Do not publicly disclose vulnerability details before Choreo Labs has completed the applicable coordinated disclosure process.

To report abusive activity or malicious content on a Choreo Labs-owned domain, refer to [Reporting Service Abuse or Malicious Content]({{#base_path#}}/security-reporting/abuse-report/).

### Choreo Labs Support Portal

Choreo Labs product and service subscribers (customers) may report security vulnerabilities through the appropriate security mailing list or by opening a confidential support ticket through the [Choreo Labs Support Portal](https://support.choreolabs.com/).

### Confidentiality

Security vulnerability reports are handled confidentially and shared only with authorized personnel involved in their assessment, remediation, and disclosure.

<a id="what-to-include-in-the-report"></a>

## Report format

Submit a separate report for each distinct vulnerability. Findings affecting multiple endpoints, parameters, or components due to the same underlying vulnerability should be consolidated into a single report.

Provide all follow-up information in the original email thread. Repeated submissions of the same finding do not constitute separate vulnerability reports.

Reports must be submitted in English using the format below. Where a field is not applicable or cannot be verified, explicitly indicate this in the report.

Remove credentials, authentication tokens, private keys, personal data, and other sensitive information from the report and supporting evidence.

### Subject

Use the following subject format:

```text
[Suggested severity] Product or service: Short description of the vulnerability
```

The suggested severity must be Critical, High, Medium, or Low, based on the [Common Vulnerability Scoring System (CVSS) v3.1](https://www.first.org/cvss/v3.1/specification-document).

Include the affected product version where applicable.

Example:

```text
[Medium] WSO2 API Manager 4.7.0: Stored XSS in the API description field
```

### Body

Provide the following information where applicable. Use `Not applicable` or `Not verified` for information that does not apply or cannot be confirmed. Do not provide speculative or fabricated information.

```text
Product or service:
< Name of the affected product, service, or open-source project >

Deployment model:
< Self-hosted | SaaS | Hybrid >

Version:
< Product version and update level, where applicable >

Affected component:
< URL, API, endpoint, parameter, file, or feature >

Test environment:
< Relevant deployment details and configurations >

Security guidelines applied:
< Applicable guidelines and relevant configuration changes >

Vulnerability type:
< Vulnerability category and CWE ID, if known >

Prerequisites:
< Required authentication, privileges, permissions, or conditions >

Summary:
< Brief description of the vulnerability >

Steps to reproduce:
< Clear and reproducible steps >

Proof of concept:
< Request, script, payload, video, or other supporting evidence >

Observed result:
< Actual behavior observed during testing >

Expected result:
< Expected secure behavior >

Security impact:
< Demonstrated impact on confidentiality, integrity, or availability >

Suggested severity:
< Suggested severity, CVSS v3.1 score and vector, and justification for the selected CVSS metrics based on the demonstrated security impact >

Suggested mitigation:
< Optional >

Existing security announcements reviewed:
< Related advisory IDs or CVE IDs, if applicable >

Latest applicable version tested:
< Yes | No, with explanation | Not applicable >

Tools used:
< Automated scanners, AI tools, or other relevant testing tools >

Acknowledgement preference:
< Name or handle for public acknowledgement, or no acknowledgement >
```

Reports must contain sufficient information to reproduce and assess the vulnerability. We may request additional information where necessary.

The suggested severity reflects the reporter's assessment and must be supported by the demonstrated security impact and applicable CVSS v3.1 metrics. Choreo Labs independently assesses the reported vulnerability and determines its final severity, classification, and reward eligibility.

### Reports prepared using automated or AI tools

Automated security testing tools and AI-assisted tools may be used to identify vulnerabilities and prepare reports. However, the reporter remains responsible for the accuracy and validity of the submitted information.

- Independently verify each finding against a running product or service.
- Confirm that the referenced endpoints, components, configuration settings, and product versions exist in the affected offering.
- Provide actual observed results rather than hypothetical attack scenarios or generated proof-of-concept output.
- Disclose the automated or AI tools used to identify the vulnerability or prepare the report.
- Review the report before submission.

The use of automated or AI-assisted tools does not, by itself, affect reward eligibility. Unverified, speculative, or fabricated findings will not be accepted.

<!-- Choreo Labs' CNA entry on cve.org links this section. -->
<a id="products-services-in-scope"></a>

## Products and services in scope

The Choreo Labs Security Reward and Acknowledgement Program covers security vulnerabilities affecting Choreo Labs products, services, and open-source projects, including self-hosted, SaaS, and hybrid offerings.

A reported vulnerability must demonstrate a genuine security impact on the confidentiality, integrity, or availability of an affected product or service to be considered for a reward.

All reported findings are subject to assessment by Choreo Labs. Reward eligibility, severity, and the applicable reward amount are determined based on the findings of the assessment, including the demonstrated impact, affected product or service, whether the issue has previously been reported or disclosed, and compliance with the program rules.

### Supported products and services

The program covers products and services offered under the following Choreo Labs platforms:

- Agent Platform
- API Platform
- Integration Platform
- Identity Platform
- Engineering Platform

These platforms include self-hosted, SaaS, and hybrid offerings.

Refer to [Choreo Labs Products](https://choreolabs.com/products/downloads/) for information on available products, platforms, and Solutions.

Choreo Labs Solutions are also eligible for acknowledgement consideration, subject to the applicable program requirements.

### Product version eligibility

Security researchers are expected to conduct their assessments against the latest released product versions.

For versioned products, reward consideration primarily applies to versions within Full Support, as defined in the [Choreo Labs Support Matrix](https://choreolabs.com/products/support-matrix/).

Findings affecting other product versions are assessed on a case-by-case basis, considering the applicable support lifecycle, demonstrated security impact, and whether the underlying vulnerability has previously been identified, addressed, or disclosed.

The acceptance of a vulnerability report does not extend the support lifecycle or security update obligations applicable to the affected product version.

### Out-of-scope environments

The following environments are excluded from the reward program and are not authorized testing targets:

- Internal development, testing, and staging environments.
- Demonstration environments.
- Choreo Labs corporate websites and internal systems.
- Subscriber-owned or customer-managed deployments other than authorized test environments controlled by the reporter.
- Third-party systems, services, and infrastructure.

Security concerns affecting these environments may still be reported through the appropriate reporting channel.

The exclusion of a deployment from authorized testing does not automatically exclude an underlying Choreo Labs product vulnerability from assessment.

### CVE assignment

Choreo Labs is a [CVE Numbering Authority (CNA)](https://www.cve.org/PartnerInformation/ListofPartners/partner/WSO2).

CVE assignment is assessed in accordance with the applicable CNA scope and CVE Program requirements.

For confirmed vulnerabilities affecting independently deployable products and components, Choreo Labs assesses CVE assignment eligibility and publishes applicable [Security Advisories]({{#base_path#}}/security-announcements/security-advisories/).

For vulnerabilities affecting Choreo Labs-managed services, including SaaS and managed components of hybrid offerings, CVE assignment is assessed based on the applicable CVE Program requirements and the nature of the vulnerability.

Vulnerabilities addressed within Choreo Labs-managed services may be communicated through [Cloud Security Bulletins]({{#base_path#}}/security-announcements/cloud-security-bulletins/) using a WSO2 reference ID.

CVE assignment, vulnerability acceptance, and reward eligibility are assessed independently.

## Non-qualifying findings

The following categories generally do not qualify for monetary rewards unless a significant security impact is demonstrated.

Choreo Labs may assess and address such findings as part of its ongoing security improvement activities.

### Findings without demonstrated security impact

- Self-XSS, where the payload can only be triggered by the user who introduces it.
- Clickjacking and tabnabbing without demonstrated security impact.
- Cross-site request forgery (CSRF) affecting actions without significant security impact.
- Open redirects without a demonstrated security impact.
- Cross-domain referrer leakage without exposure of sensitive information.
- Software version disclosure, server identification headers, and stack traces without exposure of sensitive information.
- Findings based solely on theoretical attack scenarios.
- Findings without sufficient evidence to reproduce and demonstrate the vulnerability.
- Known CVEs in third-party dependencies without demonstrated exploitability within the affected Choreo Labs product or service.
- Outdated third-party libraries or frameworks without demonstrated security impact.

### Hardening and configuration-related findings

- Findings arising solely from deployment configurations that do not follow the published security guidelines.
- Missing or weak HTTP security headers without demonstrated security impact.
- SSL/TLS configuration recommendations without demonstrated security impact.
- Missing cookie security attributes without demonstrated security impact.
- Lack of rate limiting without a demonstrated security impact.
- DNS and email authentication configuration recommendations without demonstrated security impact.
- Exposure of administrative interfaces resulting solely from deployment configurations that do not follow the published security guidelines.

### Prohibited testing activities

The following activities are prohibited and do not qualify for rewards:

- Social engineering or phishing targeting employees, subscribers, partners, or community members.
- Physical attacks against offices, infrastructure, or personnel.
- Network-level or volumetric denial-of-service attacks.
- Destructive testing or testing that disrupts shared services.
- Unauthorized access to customer or third-party systems.
- Unauthorized access to, modification of, or extraction of data belonging to other users, tenants, subscribers, or third parties.

Application-level denial-of-service vulnerabilities may be reported where the vulnerability can be safely demonstrated in an authorized, isolated test environment.

Choreo Labs determines whether a reported finding constitutes a security vulnerability and whether it qualifies for a reward.

## Rewards

Security researchers who responsibly disclose previously unknown vulnerabilities affecting Choreo Labs products and services may qualify for monetary rewards and public acknowledgement on the [Security Hall of Fame]({{#base_path#}}/security-reporting/reward-and-acknowledgement-program/hall-of-fame/).

All reported vulnerabilities are assessed by Choreo Labs. Reward eligibility, severity, and the applicable reward amount are determined based on the outcome of the assessment.

Factors considered include:

- Demonstrated security impact on the confidentiality, integrity, or availability of the affected product or service.
- Whether the vulnerability has previously been reported, disclosed, or identified internally.
- Whether the affected product, service, and finding fall within the program scope.
- The applicable product support lifecycle and whether the underlying vulnerability has already been addressed in a subsequent product version or security update.
- Compliance with the authorized testing and responsible disclosure requirements.

A confirmed vulnerability does not automatically guarantee a reward. The final decision on reward eligibility, severity, and amount rests with Choreo Labs.

Severity is assessed by Choreo Labs using the [Common Vulnerability Scoring System v3.1](https://www.first.org/cvss/specification-document).

| Severity | CVSS score  | Reward  |
| -------- | ----------- | ------- |
| Critical | 9.0 to 10.0 | USD 500 |
| High     | 7.0 to 8.9  | USD 250 |
| Medium   | 4.0 to 6.9  | USD 100 |
| Low      | 0.1 to 3.9  | USD 50  |

These reward amounts apply to eligible vulnerabilities reported on or after July 1, 2026.

Eligible vulnerabilities reported before this date qualify for a flat reward of USD 50.

Rewards are provided through an Amazon gift voucher or PayPal transfer, subject to availability and applicable restrictions.

Reward processing takes place following remediation and the applicable vulnerability announcement or disclosure process.

## Rules

To participate in the Choreo Labs Security Reward and Acknowledgement Program, reporters must comply with the following requirements.

### Authorized security testing

- Conduct security testing only against self-hosted deployments on infrastructure you own or control, or authorized accounts and tenants within Choreo Labs offerings.
- For hybrid offerings, ensure that testing remains within the authorized boundaries of the affected components.
- Where a vulnerability can be reproduced against a self-hosted equivalent, use an isolated self-hosted test environment.
- Use test accounts and synthetic data under your control.
- Do not access, modify, delete, or extract data belonging to other users, tenants, subscribers, or third parties.
- Do not perform denial-of-service testing, resource exhaustion, large-scale fuzzing, or other disruptive testing against Choreo Labs-managed services.
- Do not establish persistence, introduce malicious artifacts, or perform activities beyond what is necessary to demonstrate the vulnerability.
- If testing results in unexpected access to sensitive information or resources outside your authorized environment, stop testing and report the finding immediately.

### Responsible disclosure

- Report vulnerabilities through the confidential channels documented in [Where to report](#where-to-report).
- Provide accurate, verified, and reproducible information.
- Maintain the confidentiality of reported vulnerabilities and follow the coordinated disclosure process.
- Do not publicly disclose vulnerability details before Choreo Labs has completed the applicable coordinated disclosure process.
- Conduct all communications related to a report through the original reporting channel.

### Reward eligibility

- Rewards are considered only for the first reporter who responsibly discloses a previously unknown vulnerability and provides sufficient information for its validation.
- Multiple reports arising from the same underlying vulnerability are generally treated as a single finding.
- Previously reported, disclosed, or internally identified vulnerabilities are generally not eligible for rewards.
- Failure to comply with the program rules may result in disqualification from reward consideration.
- Vulnerability severity, reward eligibility, reward amounts, and public acknowledgement are determined by Choreo Labs in accordance with this program.

## After you report

Choreo Labs aims to provide an initial response within seven days of receiving a security vulnerability report.

Reports are assessed in accordance with our [Vulnerability Management Process]({{#base_path#}}/security-processes/vulnerability-management-process/).

During the assessment, we may:

- Request additional information or reproduction evidence.
- Determine that the reported finding does not constitute a security vulnerability.
- Identify the finding as previously reported, disclosed, or internally known.
- Confirm the finding as a security vulnerability and proceed with the applicable remediation process.

An acknowledgement of receipt does not constitute acceptance of a vulnerability, confirmation of severity, CVE assignment, or reward eligibility.

Remediation and disclosure timelines depend on the nature and severity of the vulnerability, the affected products and services, and the applicable vulnerability management process.

For accepted vulnerabilities, Choreo Labs coordinates disclosure with the reporter in accordance with its established vulnerability management and coordinated disclosure processes.
