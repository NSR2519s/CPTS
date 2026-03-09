Every organization must perform different types of `Security assessments` on their `networks`, `computers`, and `applications` at least every so often.

The primary purpose of most types of security assessments is to find and confirm vulnerabilities are present, so we can work to `patch`, `mitigate`, or `remove` them.

## Vulnerability Assessment

`Vulnerability assessments` are appropriate for all organizations and networks. A vulnerability assessment is based on a particular security standard, and compliance with these standards is analyzed (e.g., going through a checklist).

## Penetration Tests

A pentest is a type of simulated cyber attack, and pentesters conduct actions that a threat actor may perform to see if certain kinds of exploits are possible.

`Black box` pentesting is done with no knowledge of a network's configuration or applications.

`Grey box` pentesting is done with a little bit of knowledge of the network they're testing, from a perspective equivalent to an `employee` who doesn't work in the IT department, such as a `receptionist` or `customer service agent`.

`White box` pentesting is typically conducted by giving the penetration tester full access to all systems, configurations, build documents, etc., and source code if web applications are in-scope.

`Network` or `infrastructure` pentesters assess all aspects of a computer network, including its `networking devices` such as routers and firewalls, workstations, servers, and applications.

`Physical` pentesters try to leverage physical security weaknesses and breakdowns in processes to gain access to a facility such as a data center or office building.

- Can you open a door in an unintended way?
- Can you tailgate someone into the data center?
- Can you crawl through a vent?

`Social engineering` pentesters test human beings.

- Can employees be fooled by phishing, vishing (phishing over the phone), or other scams?
- Can a social engineering pentester walk up to a receptionist and say, "yes, I work here?"



## Vulnerability Assessments vs Penetration Tests

`Vulnerability Assessments` and Penetration Tests are two completely different assessments. Vulnerability assessments look for vulnerabilities in networks without simulating cyber attacks.

`Penetration tests`, depending on their type, evaluate the security of different assets and the impact of the issues present in the environment.A `pentest` is a simulated cyber attack to see if and how the network can be penetrated.

![[VulnerabilityAssessment_Diagram_02.png]]

An organization may benefit more from a `vulnerability assessment` over a penetration test if they want to receive a view of commonly known issues monthly or quarterly from a third-party vendor. However, an organization would benefit more from a `penetration test` if they are looking for an approach that utilizes manual and automated techniques to identify issues outside of what a vulnerability scanner would identify during a vulnerability assessment.

## Security Audits

`Security audits` are typically requirements from outside the organization, and they're typically mandated by `government agencies` or `industry associations` to assure that an organization is compliant with specific security regulations.

Eg:- The [PCI-DSS "Payment Card Industry Data Security Standard"](https://www.pcicomplianceguide.org/faq/#1). 

### Bug Bounties

`Bug bounty programs` are implemented by all kinds of organizations. They invite members of the general public, with some restrictions (usually no automated scanning), to find security vulnerabilities in their applications.

### Red Team Assessments

A red team is a type of evasive black box pentesting, simulating all kinds of cyber attacks from the perspective of an external threat actor.

### Purple Team Assessments

A `blue team` consists of defensive security specialists. These are often people who work in a SOC (security operations center) or a CSIRT (computer security incident response team).

`Purple teams` are formed when `offensive` and `defensive` security specialists work together with a common goal, to improve the security of their network.