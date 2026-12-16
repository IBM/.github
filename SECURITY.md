# Security Policy

## Overview

IBM takes the security of its open-source projects seriously. This policy explains **how to report vulnerabilities to IBM**, **how we coordinate disclosure**, and **what reporters and users can expect**.

## Security Vulnerability Reporting

> [!IMPORTANT]
> **Please do not report security vulnerabilities through public GitHub issues.**

To ensure prompt and secure handling, report vulnerabilities to **IBM's Product Security Incident Response Team (PSIRT)** through the [IBM Vulnerability Disclosure Program on HackerOne](https://hackerone.com/ibm?type=team). This is the **preferred and fastest** reporting method.

Alternatively, you may submit a report by email or through the anonymous reporting form, in accordance with the guidelines provided on the [IBM Security Vulnerability Management pages](https://www.ibm.com/trust/security-vulnerability-management).

> [!TIP]
> Due to the overwhelming amount of reports we receive, there can be a delay. Please be patient, and the PSIRT team will reach out to you as soon as they can.

## What to include

- Affected component/version, commit(s), PoC (if available), impact, and environment.
- Suggested remediation or workaround (optional).
- If you need encrypted mail, use IBM's PGP key available on the [IBM Security Vulnerability Management page](https://www.ibm.com/trust/security-vulnerability-management).

## Coordinated Disclosure

We collaborate privately to validate and fix; then publish an **IBM Security Advisory** (and CVE where appropriate) with patched releases and mitigation notes. If the issue spans multiple ecosystems/vendors, we may follow **multi-party coordination** practices (FIRST/CERT/CISA VINCE).

## Versioning, Releases & Backports

We ship patched releases and note whether **backports** are feasible.

If a breaking change is required, we provide mitigations/workarounds in the advisory.

## Contact

For non-security questions, use normal issue templates. For **security**, use the [IBM Vulnerability Disclosure Program on HackerOne](https://hackerone.com/ibm?type=team) noted above.
