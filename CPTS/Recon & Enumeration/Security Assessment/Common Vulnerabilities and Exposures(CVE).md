
## Open Vulnerability Assessment Language(OVAL)

- [Open Vulnerability Assessment Language (OVAL)](https://oval.mitre.org/) is a publicly available information security international standard used to evaluate and detail the system's current state and issues.
- OVAL provides a language to understand encoding system attributes and various content repositories shared within the security community.
- Additionally, OVAL is also used by the U.S. National Institute of Standards and Technology's (NIST) Security Content Automation Protocol (SCAP).


## OVAL Process

![[VulnerabilityAssessment_Diagram_05.png]]

The goal of the OVAL language is to have a three-step structure during the assessment process that consists of:

- Identifying a system's configurations for testing
- Evaluating the current system's state
- Disclosing the information in a report

The information can be described in various types of states, including: `Vulnerable`, `Non-compliant`, `Installed Asset`, and `Patched`.

## OVAL Definitions

The OVAL definitions are recorded in an XML format to discover any software vulnerabilities, misconfigurations, programs, and additional system information taking out the need to exploit a system.

The four main classes of OVAL definitions consist of:

- `OVAL Vulnerability Definitions`: Identifies system vulnerabilities
- `OVAL Compliance Definitions`: Identifies if current system configurations meet system policy requirements
- `OVAL Inventory Definitions`: Evaluates a system to see if a specific software is present
- `OVAL Patch Definitions`: Identifies if a system has the appropriate patch.

Additionally, the `OVAL ID Format` consist of a unique format that consists of "oval:Organization Domain Name:ID Type:ID Value". The `ID Type` can fall into various categories including: definition (`def`), object (`obj`), state (`ste`), and variable (`var`). An example of a unique identifier would be `oval:org.mitre.oval:obj:1116`.

## Common Vulnerabilities and Exposures (CVE)
[Common Vulnerabilities and Exposures (CVE)](https://cve.mitre.org/) is a publicly available catalog of security issues sponsored by the United States Department of Homeland Security (DHS). Each security issue has a unique CVE ID number assigned by the CVE Numbering Authority (CNA).

The following chart explains how a CVE ID may be assigned to a vulnerability.

![[VulnerabilityAssessment_Diagram_01.png]]

## Stages of Obtaining a CVE

1. Identify if a CVE is Required & Relevant
2. Reach out to a affected product vendor
3. Identify if request should be for vendor CNA or Third party CNA
4. Identify if request should be for vendor CNA or third party CNA
5. Requesting CVE ID through CVE web form
6. Confirmation of CVE form
7. Receival of CVE ID
8. Public disclosure of CVE ID
9. Announcing of CVE
10. Providing Information to The CVE Team


