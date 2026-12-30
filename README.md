# Avataa Dataflow v3 — Critical Remote Code Execution Vulnerability

| Field | Value |
|---|---|
| Advisory ID | AV-2026-F005 |
| Product | Avataa Dataflow (`avataa/avataa-dataflow`) |
| Affected versions | All versions before `3.0.104` |
| Fixed version | `3.0.104` |
| Confirmed vulnerable image | `3.0.102-vk1` (container image digest `sha256:a702bd5c21e1264c03964df18766486a98ae7c6c7b40a405be878d372709622b`) |
| Severity | Critical — CVSS 3.1: 9.9 |
| CVSS vector | [`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H`](https://www.first.org/cvss/calculator-3-1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H) |
| Weaknesses | CWE-94, CWE-22, CWE-427, CWE-862 |
| CVE | Not assigned yet — this advisory is the public reference for a CVE request to the MITRE CNA of Last Resort |
| Vendor status | Privately notified; remediation acknowledged by the vendor; fixed image `3.0.104` released; no vendor advisory or CVE was issued by the vendor at the time of publication |
| Public advisory | This repository |

## Summary

Avataa Dataflow v3 contains a critical authenticated remote code execution vulnerability. Any authenticated user with a valid bearer token — without any Dataflow or administrator role — can cause arbitrary code to execute inside the Dataflow service container.

All versions before `3.0.104` are affected. The issue was confirmed on image `avataa/avataa-dataflow:3.0.102-vk1`.

## Impact

- Arbitrary code execution inside the container.
- Potential access to container environment variables, mounted credentials and service account tokens, and internal services reachable from the pod.
- Potential compromise of the confidentiality and integrity of processed data.
- The vulnerable component crosses a trust boundary from the public API into the container/cluster execution context.

## Remediation

Upgrade to Avataa Dataflow `3.0.104` or later.


## Disclosure and CVE status

- The vendor was notified privately and acknowledged remediation.
- The vendor declined to request a CVE.
- A fixed image, `avataa/avataa-dataflow:3.0.104`, has been released.
- A CVE ID will be requested through the MITRE CNA of Last Resort; this advisory is the public reference for that request.
- The CVE field will be updated when an ID is assigned.
- No exploit code, payloads, proof-of-concept files, request/response captures, or production/customer data are included in this repository. Detailed technical information is shared privately with the vendor and the CVE Program on request.

## References

- [avataa/avataa-dataflow tags](https://hub.docker.com/r/avataa/avataa-dataflow/tags)
- [CWE-94: Improper Control of Generation of Code](https://cwe.mitre.org/data/definitions/94.html)
- [CWE-22: Improper Limitation of a Pathname to a Restricted Directory](https://cwe.mitre.org/data/definitions/22.html)
- [CWE-427: Uncontrolled Search Path Element](https://cwe.mitre.org/data/definitions/427.html)
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html)
- [CVSS 3.1 Calculator](https://www.first.org/cvss/calculator-3-1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H)
