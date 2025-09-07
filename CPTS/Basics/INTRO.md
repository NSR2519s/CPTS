
![[0-PT-Process-PRE.webp]]

The entire pre-engagement process consists of three essential components:

1. Scoping questionnaire
    
2. Pre-engagement meeting
    
3. Kick-off meeting

It is vital to determine early on in the process who has signatory authority for the contract, Rules of Engagement documents, and who will be the primary and secondary points of contact, technical support, and contact for escalating any issues.

#### Timeline for the required Document - Pre Engagement

|**Document**|**Timing for Creation**|
|---|---|
|`1. Non-Disclosure Agreement` (`NDA`)|`After` Initial Contact|
|`2. Scoping Questionnaire`|`Before` the Pre-Engagement Meeting|
|`3. Scoping Document`|`During` the Pre-Engagement Meeting|
|`4. Penetration Testing Proposal` (`Contract/Scope of Work` (`SoW`))|`During` the Pre-engagement Meeting|
|`5. Rules of Engagement` (`RoE`)|`Before` the Kick-Off Meeting|
|`6. Contractors Agreement` (Physical Assessments)|`Before` the Kick-Off Meeting|
|`7. Reports`|`During` and `after` the conducted Penetration Test|
Note: Our client may provide a separate scoping document listing in-scope IP addresses/ranges/URLs and any necessary credentials but this information should also be documented as an appendix in the RoE document.


# The PenTest

### 1. Information Gathering

We can divide Information Gathering process into the following categories:

1.  Open-Source Intelligence
2.  Infrastructure Enumeration
3.  Service Enumeration
4.  Host Enumeration

#### Private and Public SSH Keys
#### Infrastructure Enumeration

#### Service Enumeration

#### Host Enumeration

#### Pillaging


We can find vulnerability disclosures for each component using many different sources. These include, but are not limited to:

||||
|---|---|---|
|[CVEdetails](https://www.cvedetails.com/)|[Exploit DB](https://www.exploit-db.com)|[Vulners](https://vulners.com)|
|[Packet Storm Security](https://packetstormsecurity.com)|[NIST](https://nvd.nist.gov/vuln/search?execution=e2s1)||



## Folder Structure

```shell-session
Kage2519@htb[/htb]$ tree Projects/

Projects/
└── Acme Company
    ├── EPT
    │   ├── evidence
    │   │   ├── credentials
    │   │   ├── data
    │   │   └── screenshots
    │   ├── logs
    │   ├── scans
    │   ├── scope
    │   └── tools
    └── IPT
        ├── evidence
        │   ├── credentials
        │   ├── data
        │   └── screenshots
        ├── logs
        ├── scans
        ├── scope
        └── tools
```
