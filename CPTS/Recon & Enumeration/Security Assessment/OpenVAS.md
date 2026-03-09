[OpenVAS](https://openvas.org/), by Greenbone Networks, is a publicly available vulnerability scanner. Greenbone Networks has an entire Vulnerability Manager, part of which is the OpenVAS scanner.
## Installing Package


First, we can start by installing the tool:

```
sudo apt-get update && apt-get -y full-upgrade
sudo apt-get install gvm && openvas
```

Next, to begin the installation process, we can run the following command below:

`gvm-setup`

### Starting OpenVas

gvm-start

---
# OpenVAS Scan

## Configuration 

- Before setting up any scans, it is best to configure the targets for the scan.
- If you navigate to the `Configurations` tab and select `Targets`, you will see targets that have been already added to the application.
- ![[targets.png]]

- To add your own, click the icon highlighted below and add an individual target or a host list.
- You also can configure other options such as the ports, authentication, and methods of identifying if the host is reachable.
- For the `Alive Test`, the `Scan Config Default` option from OpenVAS leverages the `NVT Ping Host` in the `NVT Family`.

OpenVAS has various scan configurations to choose from for scanning a network. We recommend only leveraging the ones below, as other options could cause system disruptions on a network:

- `Base`: This scan configuration is meant to enumerate information about the host's status and operating system information. This scan configuration does not check for vulnerabilities.
    
- `Discovery`: This scan configuration is meant to enumerate information about the system. The configuration identifies the host's services, hardware, accessible ports, and software being used on the system. This scan configuration also does not check for vulnerabilities.
    
- `Host Discovery`: This scan configuration solely tests whether the host is alive and determines what devices are `active` on the network. This scan configuration does not check for vulnerabilities as well. _OpenVAS leverages ping to identify if the host is alive._
    
- `System Discovery`: This scan enumerates the target host further than the 'Discovery Scan' and attempts to identify the operating system and hardware associated with the host.
    
- `Full and fast`: This configuration is recommended by OpenVAS as the safest option and leverages intelligence to use the best NVT checks for the host(s) based on the accessible ports.

OpenVAS provides the scan results in a report that can be accessed when you are on the `Scans` page, as shown below.