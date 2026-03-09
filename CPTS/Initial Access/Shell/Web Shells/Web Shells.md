
### 1. Introduction

 A `web shell` is a browser-based shell session we can use to interact with the underlying operating system of a web server.

### 2. Laudanum, One Webshell to Rule them all

1. Laudanum is a repository of ready-made files that can be used to inject onto a victim and receive back access via a reverse shell, run commands on the victim host right from the browser, and more.
2. The repo includes injectable files for many different web application languages to include `asp, aspx, jsp, php,` and more.
3. You can get it [here](https://github.com/jbarcia/Web-Shells/tree/master/laudanum).

#### 2.1 Working with Laudanum

4. The Laudanum files can be found in the `/usr/share/laudanum` directory.
5. Before using the different files, be sure to read the contents and comments to ensure you take the proper actions.

#### 2.2 Laudanum Demonstration

##### 2.2.1 Move a Copy for Modification

```shell-session
Kage2519@htb[/htb]$ cp /usr/share/laudanum/aspx/shell.aspx /home/tester/demo.aspx
```

6. Add your IP address to the `allowedIps` variable on line `59`.
7. It can be prudent to remove the ASCII art and comments from the file. These items in a payload are often signatured on and can alert the defenders/AV to what you are doing.

##### 2.2.2 Modify the Shell for Use

8. Now we can make use for any file upload functionality on an aspx webpage to upload this webshell.
9. Once the upload is successful, you will need to navigate to your web shell to utilize its functions.
##### 2.2.3 Navigate to Our Shell

10. We can now utilize the Laudanum shell we uploaded to issue commands to the host. We can see in the example that the `systeminfo` command was run.

![[laud-nav.png]]

##### 2.2.4 Shell Success

![[laud-success.png]]

### 3. Antak Webshell

#### 3.1 ASPX Explained

- `Active Server Page Extended` (`ASPX`) is a file type/extension written for [Microsoft's ASP.NET Framework](https://docs.microsoft.com/en-us/aspnet/overview).
- On a web server running the ASP.NET framework, web form pages can be generated for users to input data.
- On the server side, the information will be converted into HTML. We can take advantage of this by using an ASPX-based web shell to control the underlying Windows operating system.

#### 3.2 Antak Webshell

- Antak is a web shell built in ASP.Net included within the [Nishang project](https://github.com/samratashok/nishang)
- Nishang is an Offensive PowerShell toolset that can provide options for any portion of your pentest.
- Since we are focused on web applications for the moment, let's keep our eyes on `Antak`.
- Antak utilizes PowerShell to interact with the host, making it great for acquiring a web shell on a Windows server.

---

#### 3.2 Working with Antak

1. The Antak files can be found in the `/usr/share/nishang/Antak-WebShell` directory.
```shell-session
Kage2519@htb[/htb]$ ls /usr/share/nishang/Antak-WebShell

antak.aspx  Readme.md
```
2. Antak web shell functions like a Powershell Console.It can also execute scripts in memory and encode commands you send.
3. `cp /usr/share/nishang/Antak-webshell/antak.aspx /home/tester/antak.aspx`
4. Make sure you set credentials for access to the web shell. Modify `line 14`.This can help make your operations more secure by ensuring random people can't just stumble into using the shell.
5. It can be prudent to remove the ASCII art and comments from the file. These items in a payload are often signatured on and can alert the defenders/AV to what you are doing.

---

### 4. PHP Web Shells

- Hypertext Preprocessor or [PHP](https://www.php.net) is an open-source general-purpose scripting language typically used as part of a web stack that powers a website.
- PHP is the most popular `server-side programming language`.PHP is used by `78.6%` of all websites whose server-side programming language we know.
- If a web server uses PHP we can upload a PHP web shell to gain access.
- We can use [WhiteWinterWolf's PHP Web Shell](https://github.com/WhiteWinterWolf/wwwolf-php-webshell).
- We can then utilise any `File Upload` functionality on the website to upload our shell. 
- If the website imposes file extension checking we can attempt to bypass it using `Burpsuite`.
#### 4.1 Bypassing File Type Restriction

1. With Burp open and our web browser proxy settings properly configured, we can now upload the PHP web shell.
2. Click the browse button, navigate to wherever our .php file is stored on our attack box, and select open and `Save` (we may need to accept the PortSwigger Certificate).
3. It will seem as if the web page is hanging, but that's just because we need to tell Burp to forward the HTTP requests.
4. Forward requests until you see the POST request containing our file upload.
##### Post Request
![[burp.png]]

5. We will change Content-type from `application/x-php` to `image/gif`. This will essentially "trick" the server and allow us to upload the .php file, bypassing the file type restriction.
6. Once we do this, we can select `Forward` twice, and the file will be submitted. We can turn the Burp interceptor off now and go back to the browser to see the results.
7. We can now attempt to use our web shell. Using the browser, navigate to this directory  `/images/vendor/connect.php`.
8. This executes the payload and provides us with a non-interactive shell session entirely in the browser, allowing us to execute commands on the underlying OS.
##### Webshell Success
![[web_shell_now.png]]

---
### 5. Considerations when dealing with Web Shells

When utilizing web shells, consider the below potential issues that may arise during your penetration testing process:

1. Web applications sometimes automatically delete files after a pre-defined period.
2. Limited interactivity with the operating system in terms of navigating the file system, downloading and uploading files, chaining commands together may not work (ex. `whoami && hostname`), slowing progress, especially when performing enumeration -Potential instability through a non-interactive web shell.
3. Greater chance of leaving behind proof that we were successful in our attack.