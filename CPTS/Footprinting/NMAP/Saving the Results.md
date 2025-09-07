
`Nmap` can save the results in 3 different formats.

- Normal output (`-oN`) with the `.nmap` file extension
- Grepable output (`-oG`) with the `.gnmap` file extension
- XML output (`-oX`) with the `.xml` file extension
- We can also specify the option (`-oA`) to save the results in all formats.

```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.28 -p- -oA target
```

|**Scanning Options**|**Description**|
|---|---|
|`10.129.2.28`|Scans the specified target.|
|`-p-`|Scans all ports.|
|`-oA target`|Saves the results in all formats, starting the name of each file with 'target'.|

XML format helps us to convert the output into HTML format which makes the report very easy to read and ingest. 

We can convert xml output to HTML usin the following command:- 
```shell-session
Kage2519@htb[/htb]$ xsltproc target.xml -o target.html
```

And the HTML output looks something like this:- 
#### Nmap Report

![Nmap scan report for IP 10.10.10.28 shows open ports: 22 (SSH), 25 (SMTP), 80 (HTTP). Scanned on June 16, 2020.](https://academy.hackthebox.com/storage/modules/19/nmap-report.png)

