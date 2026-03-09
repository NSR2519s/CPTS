- Enumeration stands for information gathering using active (scans) and passive (use of third-party providers) methods.

- Information can be gathered from domains, IP addresses, accessible services, and many other sources.

- `OSINT is based exclusively on passive information gathering.`

-  Post identification of targets in the client's infra we need to examine the individual services and protocols.
- `Our goal is not to get at the systems but to find all the ways to get there.`

**Core Principles of Enumeration:-**

| **`No.`** | **`Principle`**                                                        |
| --------- | ---------------------------------------------------------------------- |
| 1.        | There is more than meets the eye. Consider all points of view.         |
| 2.        | Distinguish between what we see and what we do not see.                |
| 3.        | There are always ways to gain more information. Understand the target. |
### Enumeration Methedology

A dynamic enumeration process divided into three different levels:-

|`Infrastructure-based enumeration`|`Host-based enumeration`|`OS-based enumeration`|
|---|---|---|

![Flowchart illustrating enumeration processes: OS-based, host-based, and infrastructure-based. It includes OS setup, privileges, processes, accessible services, gateway, and internet presence, with detailed subcategories like OS type, network config, users, tasks, service type, firewalls, and domains.](https://academy.hackthebox.com/storage/modules/112/enum-method3.png)

Note: The components of each layer shown represent the main categories and not a full list of all the components to search for. Additionally, it must be mentioned here that the first and second layer (Internet Presence, Gateway) does not quite apply to the intranet, such as an Active Directory infrastructure. The layers for internal infrastructure will be covered in other modules.

These layers are designed as follows:

| **Layer**                | **Description**                                                                                                                                                                                         | **Information Categories**                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `1. Internet Presence`   | `The goal of this layer is to identify all possible target systems and interfaces that can be tested.`                                                                                                  | Domains, Subdomains, vHosts, ASN, Netblocks, IP Addresses, Cloud Instances, Security Measures      |
| `2. Gateway`             | `The goal is to understand what we are dealing with and what we have to watch out for.`                                                                                                                 | Firewalls, DMZ, IPS/IDS, EDR, Proxies, NAC, Network Segmentation, VPN, Cloudflare                  |
| `3. Accessible Services` | `This layer aims to understand the reason and functionality of the target system and gain the necessary knowledge to communicate with it and exploit it for our purposes effectively.`                  | Service Type, Functionality, Configuration, Port, Version, Interface                               |
| `4. Processes`           | Identify the internal processes, sources, and destinations associated with the services.<br><br>`The goal here is to understand these factors and identify the dependencies between them.`              | PID, Processed Data, Tasks, Source, Destination                                                    |
| `5. Privileges`          | Identification of the internal permissions and privileges to the accessible services.<br><br>`It is crucial to identify these and understand what is and is not possible with these privileges.`        | Groups, Users, Permissions, Restrictions, Environment                                              |
| `6. OS Setup`            | Identification of the internal components and systems setup.<br><br>`The goal here is to see how the administrators manage the systems and what sensitive internal information we can glean from them.` | OS Type, Patch Level, Network config, OS Environment, Configuration files, sensitive private files |


A normal penetration test visualised with the above framework would look something like below:- 

![[Pasted image 20250620123104.png]]The squares represent the gaps/vulnerabilities.