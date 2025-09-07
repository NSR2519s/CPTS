
## **MySQL – Core Concepts & Workflow**

### **1. What MySQL Is**

- **Open-source relational database management system (RDBMS)** developed and maintained by Oracle.
    
- Uses **SQL (Structured Query Language)** to manage and query data.
    
- Designed for **fast, efficient** storage and retrieval of large datasets.
    
- Data is stored in an **organized, space-efficient** manner.
    

---

### **2. Architecture – Client-Server Model**

- **MySQL Server** → The core database engine; handles storage, indexing, query processing, and data distribution.
    
- **MySQL Client(s)** → Applications or interfaces that send queries to the server (can be command-line tools, GUIs, or web apps).
    
- Communication happens over **TCP/IP**, **Unix sockets**, or **named pipes**.
    

---

### **3. How Data Is Stored**

- **Databases** contain **tables** → made up of **rows (records)** and **columns (fields)** with specific **data types** (INT, VARCHAR, DATE, etc.).
    
- Tables can be linked using **relationships** (foreign keys).
    
- MySQL databases are often exported or backed up as **`.sql` files** (e.g., `wordpress.sql`).
    
- Storage engines (e.g., **InnoDB**, **MyISAM**) control how data is stored, indexed, and locked.
    

---

### **4. Typical Uses**

- Powers **dynamic websites** and applications (common in **LAMP** or **LEMP** stacks):
    
    - **LAMP** = Linux + Apache + MySQL + PHP
        
    - **LEMP** = Linux + Nginx + MySQL + PHP
        
- Stores site/application data like:
    
    - Content: headers, text, meta tags, form inputs
        
    - User info: usernames, permissions, email addresses, passwords
        
    - Resources: file links, media paths, configuration values
        
- Example: **WordPress** stores all posts, users, and site settings in MySQL.
    

---

### **5. Security & Sensitive Data**

- MySQL **can store plain-text passwords** but should store them **encrypted** (hashed with salts) before insertion—usually done in application code (e.g., PHP).
    
- Access control is managed by **user accounts**, **privileges**, and **host-based restrictions**.
    
- Connections can be **local-only** (localhost) or **remote** (over LAN/Internet).
    

---

### **6. SQL Commands & Capabilities**

- **Data Manipulation**:
    
    - `SELECT` – retrieve data
        
    - `INSERT` – add new records
        
    - `UPDATE` – modify existing records
        
    - `DELETE` – remove records
        
- **Data Definition**:
    
    - `CREATE`, `ALTER`, `DROP` – manage tables, indexes, relationships
        
- **User Management**:
    
    - `CREATE USER`, `GRANT`, `REVOKE`, `SET PASSWORD`
        
- **Transaction Control**:
    
    - `START TRANSACTION`, `COMMIT`, `ROLLBACK`
        

---

### **7. Error Handling & Pentesting Relevance**

- Errors may reveal:
    
    - Database type/version
        
    - Table/column names
        
    - Query structure
        
- **SQL Injection (SQLi)** vulnerabilities occur when unsanitized input is embedded into queries—can lead to:
    
    - Data exfiltration
        
    - Authentication bypass
        
    - Schema modification
        
- Attackers often trigger **error-based SQLi** to gain clues about the database.
    

---

### **8. Related Technology – MariaDB**

- **MariaDB** is a **fork** of MySQL, created when its lead developer left after Oracle’s acquisition.
    
- Fully open-source, compatible with MySQL in syntax and functionality, but maintained separately


### **Default Configurations**

**Syntax**:- `cat /etc/mysql/mysql.conf.d/mysqld.cnf | grep -v "#" | sed -r '/^\s*$/d'`

```shell-session
[client]
port		= 3306
socket		= /var/run/mysqld/mysqld.sock

[mysqld_safe]
pid-file	= /var/run/mysqld/mysqld.pid
socket		= /var/run/mysqld/mysqld.sock
nice		= 0

[mysqld]
skip-host-cache
skip-name-resolve
user		= mysql
pid-file	= /var/run/mysqld/mysqld.pid
socket		= /var/run/mysqld/mysqld.sock
port		= 3306
basedir		= /usr
datadir		= /var/lib/mysql
tmpdir		= /tmp
lc-messages-dir	= /usr/share/mysql
explicit_defaults_for_timestamp

symbolic-links=0

!includedir /etc/mysql/conf.d/
```

### **Dangerous Settings**

The main options that are security-relevant are:

|**Settings**|**Description**|
|---|---|
|`user`|Sets which user the MySQL service will run as.|
|`password`|Sets the password for the MySQL user.|
|`admin_address`|The IP address on which to listen for TCP/IP connections on the administrative network interface.|
|`debug`|This variable indicates the current debugging settings|
|`sql_warnings`|This variable controls whether single-row INSERT statements produce an information string if warnings occur.|
|`secure_file_priv`|This variable is used to limit the effect of data import and export operations.|
- The settings `user`, `password`, and `admin_address` are security-relevant because the entries are made in plain text.
- If we get another way to read configuration files or even a shell, we can see the file and the username and password for the MySQL server.
- The `debug` and `sql_warnings` settings provide verbose information output in case of errors, which are essential for the administrator but should not be seen by others.
- This can help manipulate SQL injections even to have the MySQL server execute system commands.

### **Footprinting the Service**

- Usually, the MySQL server runs on `TCP port 3306`, and we can scan this port with `Nmap` to get more detailed information.

**Syntax**:- `sudo nmap <Target IP> -sV -sC -p3306 --script mysql*`

- As with all our scans, we must be careful with the results and manually confirm the information obtained because some of the information might turn out to be a false-positive.

- We can login manually using the following syntax:-

`mysql -u root -p P4SSw0rd -h <Target IP`

- The most important databases for the MySQL server are the `system schema` (`sys`) and `information schema` (`information_schema`).
- The system schema contains tables, information, and metadata necessary for management.
- The `information schema` is also a database that contains metadata. However, this metadata is mainly retrieved from the `system schema` database.
- `System schema` is a Microsoft system catalog for SQL servers and contains much more information than the `information schema`.

#### MYSQL Commands

Some of the commands we should remember and write down for working with MySQL databases are described below in the table.

|**Command**|**Description**|
|---|---|
|`mysql -u <user> -p<password> -h <IP address>`|Connect to the MySQL server. There should **not** be a space between the '-p' flag, and the password.|
|`show databases;`|Show all databases.|
|`use <database>;`|Select one of the existing databases.|
|`show tables;`|Show all available tables in the selected database.|
|`show columns from <table>;`|Show all columns in the selected table.|
|`select * from <table>;`|Show everything in the desired table.|
|`select * from <table> where <column> = "<string>";`|Search for needed `string` in the desired table.|