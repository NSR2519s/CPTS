
## Vulnerability Scanning

- `Vulnerabilities scanners typically do not exploit vulnerabilities (with some exceptions) but need a human to manually validate scan issues.`
- A `static test` would determine a vulnerability if the identified version of a particular asset has a public CVE.
- A `dynamic test` tries specific (usually benign) payloads such as weak credentials, SQL injection, or command injection on the target (i.e., a web application). If any payload returns a hit, then there's a good chance that it is vulnerable.
- Vulnerability scanning should feed into an organization's [patch management](https://en.wikipedia.org/wiki/Patch_\(computing\)) program.

## Nessus Overview


```shell-session
sudo systemctl start nessusd.service
```


### New Scan

- A new Nessus scan can be configured by clicking `New Scan`, and selecting a scan type. Scan templates fall into three categories: `Discovery`, `Vulnerabilities`, and `Compliance`.

### Discovery

In the `Discovery` section, under `Host Discovery`, we're presented with the option to enable scanning for fragile devices.

![[options.webp]]

### Assessment

Under the `Assessment` category, web application scanning can also be enabled if required, and a custom user agent and various other web application scanning options can be specified (e.g., a URL for Remote File Inclusion (RFI) testing):

![[webapp.webp]]

If desired, Nessus can attempt to authenticate against discovered applications and services using provided credentials (if running a credentialed scan), or else can perform a brute-force attack with the provided username and password lists:

![[hydra.webp]]

User enumeration can also be performed using various techniques, such as RID Brute Forcing:

![[userenum.webp]]

If we opt to perform RID Brute Forcing, we can set the starting and ending UIDs for both domain and local user accounts:

![[ridbf.webp]]

### Advanced

- On the `Advanced` tab, safe checks are enabled by default.This prevents Nessus from running checks that may negatively impact the target device or network.
- We can also choose to slow or throttle the scan if Nessus detects any network congestion, stop attempting to scan any hosts that become unresponsive, and even choose to have Nessus scan our target IP list in random order:

![[advanced.webp]]


---

# **Advanced Settings**

We can configure a number of advanced settings for Nessus and its scans, like scan policies, plugins, and credentials etc.

## Scan Policies

- Scan policies are customized scans that allow us to define specific scan options, save the policy configuration, and have them available to us under `Scan Templates` when creating a new scan.
- This gives us the ability to create targeted scans for any number of scenarios, such as a slower, more evasive scan, a web-focused scan, or a scan for a particular client using one or several sets of credentials.
- Scan policies can be imported from other Nessus scanners or exported to be later imported into another Nessus scanner.

![Policies page with options to import or create a new policy. No policies created yet.](https://academy.hackthebox.com/storage/modules/108/nessus/nessus_policies.png)

### Creating a Scan Policy

1. To create a scan policy, we can click on the `New Policy` button in the top right, and we will be presented with the list of pre-configured scans.
2. We can choose a scan, such as the `Basic Network Scan`, then customize it, or we can create our own.
3. We will choose `Advanced Scan` to create a fully customized scan with no pre-configured recommendations built-in.
4. From here, we can configure settings, add in any necessary credentials, and specify any compliance standards to run the scan against.
5. We can also choose to enable or disable entire [plugin](https://docs.tenable.com/nessus/Content/Plugins.htm) families or individual plugins.
6. Once we have finished customizing the scan, we can click on `Save`, and the newly created policy will appear in the polices list.
7. From here on, when we go to create a new scan, there will be a new tab named `User Defined` under `Scan Templates` that will show all of our custom scan policies:

![[htb_policydefined.webp]]



## Nessus Plugins

- Nessus works with plugins written in the [Nessus Attack Scripting Language (NASL)](https://en.wikipedia.org/wiki/Nessus_Attack_Scripting_Language) and can target new vulnerabilities and CVEs.
- Plugins are rated by severity level: `Critical`, `High`, `Medium`, `Low`, `Info`. At the time of this writing Tenable has published `145,973` plugins that cover `58,391` CVE IDs and `30,696` [Bugtraq](https://en.wikipedia.org/wiki/Bugtraq) IDs.
- A searchable database of all published plugins is on the [Tenable website](https://www.tenable.com/plugins).
- The `Plugins` tab provides more information on a particular detection, including mitigation.

## Scanning with Credentials

- Nessus also supports credentialed scanning and provides a lot of flexibility by supporting LM/NTLM hashes, Kerberos authentication, and password authentication.
- Credentials can be configured for host-based authentication via SSH with a password, public key, certificate, or Kerberos-based authentication.
- Credentials can be configured for host-based authentication via SSH with a password, public key, certificate, or Kerberos-based authentication.
- It can also be configured for Windows host-based authentication with a password, Kerberos, LM hash, or NTLM hash:
- 
![[creds.webp]]

---


## Working with Nessus Scan Output

**Note:** These scan reports should only be shared as either an appendix or supplementary data to a custom penetration test/vulnerability assessment report. They should not be given to a client as the final deliverable for any assessment type.

### KB (Knowledge Base)

In the context of Nessus, the **KB** stands for **Knowledge Base**. It’s a collection of predefined security checks, vulnerabilities, and best practices that the scanner uses to identify security issues in the system being scanned.

- **What it contains**: The KB contains information on known vulnerabilities (like CVEs—Common Vulnerabilities and Exposures), exploits, misconfigurations, and security recommendations.
    
- **Purpose**: Nessus uses this Knowledge Base to compare the scanned system against a list of known issues. If the system matches any of the vulnerabilities listed in the KB, Nessus flags it as a security risk.
    

Essentially, the **KB** is like a giant library of vulnerabilities and security flaws that Nessus uses to check your system for weaknesses.

### Audit Trail

An **Audit Trail** in Nessus is a log or record of all activities and actions taken during a scan or assessment. It’s essentially a history of what the scanner has done, who performed the scan, and what was found.

- **What it tracks**: It logs things like scan configurations, scan results, vulnerabilities found, and even who ran the scan and when it was completed.
    
- **Purpose**: The Audit Trail is useful for tracking the details of the scan process and providing accountability. It’s especially helpful in environments where security audits or compliance standards require proof of scanning and the steps taken to assess system security.
    

In simple terms, the **Audit Trail** is like a detailed "logbook" that records everything Nessus has done during a scan, ensuring you can always go back and review the process or findings if needed.

### Exporting Nessus Scans

- Nessus also gives the option to export scans into two formats `Nessus (scan.nessus)` or `Nessus DB (scan.db)`.
- The `.nessus` file is an `.xml` file and includes a copy of the scan settings and plugin outputs.
- The `.db` file contains the `.nessus` file and the scan's KB, plugin Audit Trail, and any scan attachments.

Scripts such as the [nessus-report-downloader](https://raw.githubusercontent.com/eelsivart/nessus-report-downloader/master/nessus6-report-downloader.rb) can be used to quickly download scan results in all available formats from the CLI using the Nessus REST API:

`./nessus_downloader.rb`

---

# Scanning Issues

A few best practices should be taken into consideration before starting a scan.
### Mitigating Issues

1. Some firewalls will cause us to receive scan results showing either all ports open or no ports open. If this happens, a quick fix is often to configure an Advanced Scan and disable the `Ping the remote host` option.
- This will stop the scan from using ICMP to verify that the host is "live" and instead proceed with the scan.
2. In sensitive networks, we can use rate-limiting to minimize impact. For example, we can adjust `Performance Options` and modify `Max Concurrent Checks Per Host` if the target host is often under heavy load, such as a widely used web application.
- This will limit the number of plugins used concurrently against the host.
3. We can avoid scanning legacy systems and choose the option not to scan printers.
- If a host is of particular concern, it should be left out of the target scope or we can use the `nessusd.rules` file to configure Nessus scans.More information about it you can find [here](https://community.tenable.com/s/article/What-is-the-Nessus-rules-file?language=en_US).
4. Unless specifically requested, we should never perform [Denial of Service checks](https://www.tenable.com/plugins/nessus/families/Denial%20of%20Service).We can ensure that these types of plugins are not used by always enabling the ["safe checks"](https://www.tenable.com/blog/understanding-the-nessus-safe-checks-option) option when performing scans to avoid any network plugins that can have a negative impact on a target, such as crashing a network daemon.

### Network Impact

- It is also essential to keep in mind the potential impact of vulnerability scanning on a network, especially on low bandwidth or congested links. This can be measured using [vnstat](https://humdi.net/vnstat/):

`sudo apt install vnstat`

Let's monitor the `eth0` network adapter before running a Nessus scan:

`sudo vnstat -l -i eth0`

and then we can compare the network stress during a Nessus scan to figure the load on the network.

When comparing the results, we can see that the number of bytes and packets transferred during a vulnerability scan is quite significant and can severely impact a network if not tuned properly or performed against fragile/sensitive devices.