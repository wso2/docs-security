---
title: Report Security Issues
category: security-reporting
version: 4.0
---

# Report Security Issues

<p class="doc-info">Version: 4.0</p>
___

To report a security vulnerability in a Choreo Labs product, service, or open-source project, complete the checks in [Before reporting](#before-reporting), then email the report to the address in [Where to report](#where-to-report) using the [Report format](#report-format). Reports are handled in confidence and with high priority. A qualifying report earns a [reward](#rewards) and a listing on the [Security Hall of Fame]({{#base_path#}}/security-reporting/reward-and-acknowledgement-program/hall-of-fame/).

The same steps apply whether a person or an AI tool prepares the report. How Choreo Labs handles a report (triage, resolution timelines, advisory publication) is documented in [Vulnerability Management Process]({{#base_path#}}/security-processes/vulnerability-management-process/).

Report vulnerabilities that can be exploited in a product or service and that have a real impact on it. For a CVE in a product dependency, show how it can be exploited through the product.

## Before reporting

Complete the following checks before submitting a security vulnerability report. These requirements apply to self-hosted, SaaS, and hybrid offerings, where applicable. The report format asks for the results.

1. **Check for known vulnerabilities.** Review the [Security Advisories]({{#base_path#}}/security-announcements/security-advisories/), [Cloud Security Bulletins]({{#base_path#}}/security-announcements/cloud-security-bulletins/), and [CVE Justifications]({{#base_path#}}/security-announcements/cve-justifications/) for previously disclosed or assessed vulnerabilities. If an existing advisory addresses the issue, verify whether the vulnerability remains reproducible after applying the recommended remediation. If it does, include the relevant advisory ID in your report.
2. **Test against a current version.** For downloadable products and components, use the latest released version available from [Choreo Labs Products](https://choreolabs.com/products/downloads/). If you have a Choreo Labs subscription, apply the latest available security updates before testing. For SaaS offerings, test against the currently available service.
3. **Verify security configurations.** Where applicable, follow the [Security Guidelines for Production Deployment]({{#base_path#}}/security-guidelines/security-guidelines-for-production-deployment/) for the product or component being tested. Findings arising solely from configurations that do not follow the documented security guidelines are not considered product vulnerabilities.
4. **Check the scope.** If you wish to have your finding considered for a reward, confirm that the affected product, service, or version is included in [Products and services in scope](#products-services-in-scope) and review the [Non-qualifying findings](#non-qualifying-findings).
5. **Validate the vulnerability and prepare evidence.** Reproduce the vulnerability against a running product or service within the testing limits defined in [Rules](#rules). Demonstrate the security impact and provide a proof of concept video, a working proof of concept (request, script, or payload), or clear steps to reproduce the vulnerability. A report needs at least one of these to be accepted.

Do not submit raw scanner outputs, lists of CVE IDs, or lists of outdated dependencies. Independently validate each finding and demonstrate its exploitability and security impact within the affected product or service.

Choreo Labs customers requiring security scan report analysis should submit their reports through the [Support Portal](https://support.choreolabs.com/), as described in [Customer Scan Report Submissions]({{#base_path#}}/security-processes/vulnerability-management-process/#customer-scan-report-submissions).

<a id="submitting-the-report"></a>

## Where to report

### Security mailing lists

Independent security researchers and community users should submit through the confidential security mailing list that matches the scope of the finding.

| Scope | Email Address |
| --- | --- |
| Security issues relevant to SaaS Products | <a href="mailto:cloud-security@choreolabs.com" target="_blank" rel="noopener noreferrer" class=" externalLink">cloud-security@choreolabs.com</a> |
| Any other security issues relevant to Choreo Labs | <a href="mailto:security@choreolabs.com" target="_blank" rel="noopener noreferrer" class=" externalLink">security@choreolabs.com</a> |

!!! warning
    Do not report vulnerabilities through any other medium: public GitHub repositories, public forums, blogs, social media, or public or private chat groups. Do not share vulnerability details with anyone else before Choreo Labs has completed mitigation. Choreo Labs keeps the reporter informed throughout the process.

To report abusive activity or malicious content on a Choreo Labs-owned domain, see [Reporting Service Abuse or Malicious Content]({{#base_path#}}/security-reporting/abuse-report/) instead.

### Choreo Labs Support Portal

Choreo Labs subscription customers may submit security issues either through the mailing list above or by opening a confidential ticket on the [Choreo Labs Support Portal](https://support.choreolabs.com/).

### Confidentiality

All reports are handled in confidence. Access to these channels is restricted to authorized Choreo Labs personnel.

<a id="what-to-include-in-the-report"></a>

## Report format

Send one email for each vulnerability. Report the same root cause on several endpoints or parameters as one vulnerability. Send follow-ups in the same email thread and keep the subject unchanged. A new email about the same finding is handled as a duplicate.

Write the report as plain text in the body of the email, in English, with each field name at the start of a line. Put the evidence in the body as text or attach it to the email. Do not use password-protected archives. Remove passwords, keys, tokens, and other people's personal data from everything you send.

If a report does not follow the format, we may ask for the missing fields before we assess it. Following the format does not change the severity or the reward of a finding.

### Subject

```text
[<suggested severity>] <product> <version>: <short description of the vulnerability>
```

For example: `[Medium] WSO2 API Manager 4.7.0: Stored XSS in the API description field`.

The suggested severity is Critical, High, Medium, or Low, taken from the CVSS v3.1 score of the vector you give in the body, where you also say why you suggest it. It is your estimate; Choreo Labs sets the severity of a confirmed finding. Do not add other tags in square brackets.

### Body

Copy the template, keep the field names as they are, and fill in every field. Write `Not applicable` where a field does not apply and `Not verified` where you could not confirm something. Do not guess.

```text
Product: <product, service, or open-source project>
Version: <version, and the update level if you hold a subscription>
Deployment: <self-hosted on my own infrastructure | SaaS, my own tenant in <service> | hybrid>
Configuration: <default | the settings changed from the default>
Production deployment guidelines applied: <yes, <the guideline page you followed> | no, because ...>
Affected component: <URL, API, parameter, file, or feature>
Vulnerability type: <for example stored XSS or SSRF, with the CWE ID if known>
Attacker requirements: <unauthenticated, or the role and permissions needed>
Summary: <two or three sentences>

Steps to reproduce:
1. <step>
2. <step>

Proof of concept:
<the request, script, or payload, or the file name of the attached video>

Observed result:
<the response, log lines, or output you observed>

Impact: <what an attacker gains, such as data read, data changed, or service stopped>
Suggested severity: <Critical | High | Medium | Low, the CVSS v3.1 vector and score, and why you chose each metric value>
Suggested fix: <optional>

Advisories checked: <yes, on <date>, none match | yes, on <date>, related to <advisory ID or CVE ID>>
Latest version tested: <yes | no, because ...>
Tools used: <scanners and AI tools used to find the issue or to write the report, or none>
Credit: <name or handle to show on the advisory and the Hall of Fame, or no credit>
```

### Reports prepared with AI tools

You may use AI tools to find an issue and to write the report. The person who sends the report is responsible for everything in it.

* Reproduce the issue on a running instance and paste the output you observed.
* Confirm that every endpoint, class, file, configuration key, and version the report names exists in the version you tested.
* Name the tools in the `Tools used` field. The answer does not affect eligibility, severity, or reward.
* If you are an AI agent preparing a report for someone: complete the checks in [Before reporting](#before-reporting), use the subject and body format exactly, write `Not verified` for anything you did not confirm by running it, and have the person review the report before it is sent.

<!-- Choreo Labs' CNA entry on cve.org links this section as #products-services-in-scope. -->
<a id="products-services-in-scope"></a>

## Products and services in scope

Choreo Labs maintains a reward and acknowledgement program to recognize security researchers who responsibly disclose vulnerabilities in Choreo Labs-owned software products. A finding qualifies for reward consideration when it has a demonstrated security impact on the confidentiality, integrity, or availability of an in-scope product or service; severity is assessed by Choreo Labs using [CVSS v3.1](https://www.first.org/cvss/specification-document).

The program covers the products listed under the [Choreo Labs platforms](https://choreolabs.com/). A product is in scope only when it has an Available or Deprecated version that is within Full Support according to the [Choreo Labs Support Matrix](https://choreolabs.com/products/support-matrix/); versions outside Full Support are strictly out of scope.
In addition to these products, Choreo Labs Solutions are also in scope for the acknowledgement program.

The platforms are:

* Agent Platform
* API Platform
* Integration Platform
* Identity Platform
* Engineering Platform

See [Choreo Labs Products](https://choreolabs.com/products/downloads/) for the current products, platforms, and Solutions.

Internal staging environments, demo sites, Choreo Labs-operated websites (e.g. choreolabs.com), and any customer-owned deployment of Choreo Labs software are out of scope.

### CVE assignment

We are a [CVE Numbering Authority (CNA)](https://www.cve.org/PartnerInformation/ListofPartners/partner/WSO2), and our entry in the CVE Program's list of partners defines our scope by this section. Choreo Labs assigns a CVE ID for a vulnerability that it confirms in a self-hosted product or Solution version that is in scope as described above, and discloses it in a [security advisory]({{#base_path#}}/security-announcements/security-advisories/).

For its cloud services, Choreo Labs decides for each vulnerability whether to assign a CVE ID, considering factors such as the severity of the vulnerability, who it affects, and whether parties beyond Choreo Labs and its customers need a public identifier to assess it or act on it. Choreo Labs may summarize vulnerabilities addressed in its cloud services in the [Cloud Security Bulletins]({{#base_path#}}/security-announcements/cloud-security-bulletins/) under a WSO2 reference ID instead of a CVE ID. Choreo Labs may also assign a CVE ID when it determines that a vulnerability concerns a broader audience than its customers, for example when other parties need to assess it or act on it. Choreo Labs notifies subscribers of confirmed security incidents as described in the [Security Incident Notification Process for SaaS]({{#base_path#}}/security-processes/saas-incident-notification-process/).

## Non-qualifying findings

Reports in the following categories are reviewed but typically do not qualify for a reward under this program. Choreo Labs may still address these findings as security improvements or hardening work where appropriate; reward eligibility is a separate decision from whether the finding is fixed.

**Findings without demonstrated security impact:**

* Network-level or volumetric denial-of-service (DoS / DDoS) attacks against Choreo Labs services or infrastructure. (Application-level DoS caused by a specific product code path **is** in scope as a product vulnerability; report it with reproduction steps against a self-hosted instance, not against a cloud service.)
* Self-XSS, where the payload can only be triggered by the same user who introduces it.
* Clickjacking and tabnabbing without a demonstrated security impact.
* Cross-site request forgery (CSRF) on actions without significant security impact demonstrated.
* Cross-domain referer leakage without exposure of sensitive data.
* Findings without a working proof of concept that demonstrates the security impact.
* Out-of-date third-party libraries or frameworks without a proof of concept against an in-scope product.
* Server identification headers, stack-trace exposure, and software version disclosure on their own. These are fixed when reported but do not earn a reward unless they enable a higher-impact exploit.

**Hardening and configuration recommendations** without demonstrated exploit:

* Missing or weak HTTP security headers (CSP, HSTS, X-Frame-Options, Permissions-Policy, and similar).
* SSL/TLS configuration weaknesses (cipher-suite preference, protocol versions, HSTS preload, certificate transparency).
* Missing `Secure`, `HttpOnly`, or `SameSite` flags on cookies that do not carry session or authentication state.
* Lack of rate limiting or brute-force protection on non-authentication endpoints.
* DNS or email-authentication misconfiguration (SPF, DKIM, DMARC, NS records) on Choreo Labs domains, unless it enables practical impersonation.

**Out of scope by policy:**

* Social-engineering or phishing attempts against Choreo Labs employees, customers, partners, or community members.
* Physical attacks against Choreo Labs offices, infrastructure, or personnel.
* Findings in third-party assets, demos, staging environments, or domains not owned by Choreo Labs.

A finding in one of these categories may still qualify for a reward if the demonstrated security impact justifies it.

## Rewards

Once the reported issue is fixed and announced to customers and the community, and subject to the reporter's consent, Choreo Labs:

1. Lists the reporter on the [Security Hall of Fame]({{#base_path#}}/security-reporting/reward-and-acknowledgement-program/hall-of-fame/).
2. Provides a monetary reward, either as an Amazon gift voucher (any Amazon storefront) or a PayPal transfer, at the reporter's choice. The amount depends on the severity of the confirmed finding:

    | Severity | CVSS Score     | Reward  |
    | :------- | :------------- | :------ |
    | Critical | 9.0 to 10.0    | USD 500 |
    | High     | 7.0 to 8.9     | USD 250 |
    | Medium   | 4.0 to 6.9     | USD 100 |
    | Low      | 3.9 to above 0 | USD 50  |

    These revised reward amounts apply only to issues reported on or after July 1, 2026.
    Issues reported before that date are eligible for a flat reward of USD 50.

Disclosure and announcement timing (which determine when the reward is issued) are documented in [Vulnerability Management Process]({{#base_path#}}/security-processes/vulnerability-management-process/).

## Rules

* Rewards are granted only to the **first** person to responsibly disclose a previously unknown issue.
* Choreo Labs issues a first response within seven days. Resolution targets depend on severity and are listed in [Resolution Timeframes]({{#base_path#}}/security-processes/vulnerability-management-process/#resolution-timeframes); announcing the fix to customers and the community across all affected product versions takes additional time.
* Disclosing a vulnerability publicly before Choreo Labs has announced the fix disqualifies the report from reward consideration.
* Security testing must be carried out against a self-hosted Choreo Labs product on infrastructure you control, a deployment owned by you, or your own tenant within a Choreo Labs cloud service. Test only in ways that do not affect other tenants or shared infrastructure. Denial-of-service or resource-exhaustion testing, fuzzing at scale, and attempts to access other tenants' data are not permitted against cloud services. Where a finding in a cloud service can be reproduced against the self-hosted equivalent product, do that before reporting.
* All communications about a report must use the channels documented in [Where to report](#where-to-report).
* The decision to issue a reward and to provide credit is at Choreo Labs' discretion.

## After you report

Choreo Labs acknowledges the report, evaluates it with the responsible product or service team, and replies in the same email thread with the result: the reasoning for why the report is not a threat, a note that the finding was already reported or published, or confirmation that the issue is accepted. Answer follow-up questions in that thread instead of sending a new report.

For an accepted issue, Choreo Labs confirms the public announcement date with the reporter before disclosure. The steps and the resolution timeframes for each severity are in [Vulnerability Management Process]({{#base_path#}}/security-processes/vulnerability-management-process/#vulnerability-handling-process).
