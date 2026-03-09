### **MSSQL Basics**

- **What it is** → Microsoft’s **SQL-based Relational Database Management System** (RDBMS).
    
- **Closed source** (unlike MySQL) → mostly found on **Windows**, but also runs on Linux/MacOS.
    
- **Best for**: Apps built on **Microsoft’s .NET framework** (tight integration).
    
- **On HTB** → you’ll _most often_ find MSSQL on **Windows targets**.
    

---

### **MSSQL Clients**

- **SSMS** (SQL Server Management Studio) → GUI for configuring & managing databases.
    
    - Installed **on server** or **any admin/dev machine**.
        
    - Saved credentials in SSMS can be a **pentesting goldmine**.
        
- **Other clients** you might use:
    
    - `mssql-cli`
        
    - SQL Server PowerShell
        
    - HeidiSQL
        
    - SQLPro
        
    - **`mssqlclient.py`** (from **Impacket**) → common in pentesting distros.
        
        - Find it with:
        
		` locate msqlclient`

		Example Output:-

		```
		/usr/bin/impacket-mssqlclient
		/usr/share/doc/python
		```

### **Default MSSQL Databases** (always present)

1. **master** → Tracks **all system info** for the SQL Server instance.
    
2. **model** → Template for **new databases**.
    
    - Change it → changes apply to _future_ databases.
        
3. **msdb** → Used by SQL Server Agent for **jobs & alerts**.
    
4. **tempdb** → Stores **temporary tables & objects**.
    
5. **resource** → **Read-only**; holds system objects.

### **Default Configuration**

- When an admin initially installs and configures MSSQL to be network accessible, the SQL service will likely run as `NT SERVICE\MSSQLSERVER`.
- Connecting from the client-side is possible through Windows Authentication, and by default, encryption is not enforced when attempting to connect.
![[auth.webp]]

- Authentication being set to `Windows Authentication` means that the underlying Windows OS will process the login request and use either the local SAM database or the domain controller (hosting Active Directory) before allowing connectivity to the database management system.

### **Dangerous Settings**

 We may benefit from looking into the following:

- MSSQL clients not using encryption to connect to the MSSQL server
    
- The use of self-signed certificates when encryption is being used. It is possible to spoof self-signed certificates
    
- The use of [named pipes](https://docs.microsoft.com/en-us/sql/tools/configuration-manager/named-pipes-properties?view=sql-server-ver15)
    
- Weak & default `sa` credentials. Admins may forget to disable this account

### **Footprinting the Service**

#### NMAP

- NMAP has default mssql scripts that can be used to target the default tcp port `1433` that MSSQL listens on.

**Syntax**:- ```
```
sudo nmap --script ms-sql-info,ms-sql-empty-password,ms-sql-xp-cmdshell,ms-sql-config,ms-sql-ntlm-info,ms-sql-tables,ms-sql-hasdbaccess,ms-sql-dac,ms-sql-dump-hashes --script-args mssql.instance-port=1433,mssql.username=sa,mssql.password=,mssql.instance-name=MSSQLSERVER -sV -p 1433 <Target IP>
```

#### Metasploit

- We can also use ==Metasploit== to run an auxiliary scanner called `mssql_ping` that will scan the MSSQL service and provide helpful information in our footprinting process.

#### Connecting with Mssqlclient.py

- If we can guess or gain access to credentials, this allows us to remotely connect to the MSSQL server and start interacting with databases using `T-SQL(Transact-SQL)`. 

**Syntax**:- `python3 mssqlclient.py Administrator@<Target IP> -windows-auth

