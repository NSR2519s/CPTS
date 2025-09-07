- When performing service scanning, we will often run into web servers running on ports 80 and 443.
- Webservers host web applications (sometimes more than 1) which often provide a considerable attack surface and a very high-value target during a penetration test.
- Proper web enumeration is critical, especially when an organization is not exposing many services or those services are appropriately patched.

## Gobuster

- After discovering a web application, it is always worth checking to see if we can uncover any hidden files or directories on the webserver that are not intended for public access.
- We can use a tool such as [ffuf](https://github.com/ffuf/ffuf) or [GoBuster](https://github.com/OJ/gobuster) to perform this directory enumeration.
- Sometimes we will find hidden functionality or pages/directories exposing sensitive data that can be leveraged to access the web application or even remote code execution on the web server itself.
### Directory/File Enumeration
- GoBuster is a versatile tool that allows for performing DNS, vhost, and directory brute-forcing.
- Dirb Simple Scan:- 
```shell-session
Kage2519@htb[/htb]$ gobuster dir -u http://10.10.10.121/ -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

- It is worth familiarizing ourselves with the various HTTP status codes, which can be found [here](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes). 
### DNS Subdomain Enumeration

- There also may be essential resources hosted on subdomains, such as admin panels or applications with additional functionality that could be exploited.
- We can use `GoBuster` to enumerate available subdomains of a given domain using the `dns` flag to specify DNS mode.
```shell-session
Kage2519@htb[/htb]$ gobuster dns -d inlanefreight.com -w /usr/share/SecLists/Discovery/DNS/namelist.txt
```

## Web Enumeration Tips

### Banner Grabbing/ Web Server Headers

- Web server headers provide a good picture of what is hosted on a web server.
- They can reveal the specific ==application framework== in use, the ==authentication options==, and whether the server is ==missing essential security options== or has been misconfigured.
- We can use `cURL` to retrieve server header information from the command line.
- Another handy tool is [EyeWitness](https://github.com/FortyNorthSecurity/EyeWitness), which can be used to take screenshots of target web applications, fingerprint them, and identify possible default credentials.

### Whatweb

- We can extract the version of web servers, supporting frameworks, and applications using the command-line tool `whatweb`.
- `Whatweb` is a handy tool and contains much functionality to automate web application enumeration across a network.
- ```shell-session

``` 
Kage2519@htb[/htb]$ whatweb 10.10.10.121

http://10.10.10.121 [200 OK] Apache[2.4.41], Country[RESERVED][ZZ], Email[license@php.net], HTTPServer[Ubuntu Linux][Apache/2.4.41 (Ubuntu)], IP[10.10.10.121], Title[PHP 7.4.3 - phpinfo()]
```

### Certificates

- SSL/TLS certificates are another potentially valuable source of information if HTTPS is in use.
- Details gained from SSL/TLS certificate could potentially be used to conduct a phishing attack if this is within the scope of an assessment.

### Robots.txt

- It is common for websites to contain a `robots.txt` file, whose purpose is to instruct search engine web crawlers such as Googlebot which resources can and cannot be accessed for indexing.

### Source Code

- It is also worth checking the source code for any web pages we come across. We can hit `[CTRL + U]` to bring up the source code window in a browser.
