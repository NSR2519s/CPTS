
### IMAP

##### Purpose:

- Access & manage emails **directly on the mail server**.
    
- Supports **folder structures** and **hierarchical mailboxes**.
    
- Ideal for syncing emails across **multiple devices/clients**.
    

##### Key Features:

- **Client–server model**: local client syncs with remote mailbox.
    
- **Online management**: emails remain on server until deleted.
    
- **Folder management**: create, rename, delete folders on the server.
    
- **Simultaneous access**: multiple users can connect at once.
    
- **Offline mode**: some clients cache mailbox locally; changes sync when online.
    
- **Command behavior**: multiple text-based (ASCII) commands sent without waiting; responses matched via identifiers.
    
- **Ports**:
    
    - **143** (default, unencrypted)
        
    - **993** (SSL/TLS encrypted)
        
- **Security**: Plaintext by default → SSL/TLS required for encryption of credentials, emails, and commands.
    
- **Authentication**: username & password after connection.
    
- **Sent mail sync**: store sent emails in IMAP folder so they appear on all clients.

##### Advantages:

- Centralized email storage → consistent across devices.
    
- Browsing emails directly on server without downloading.
    
- Custom folder structures improve organization.

##### Drawbacks:

- Requires active connection for full management.
    
- Higher storage usage on server.

## **POP3 (Post Office Protocol v3)**

##### Purpose:

- **Download emails** from the mail server to a local client.
    
- Minimal server-side management.

##### Key Features:

- **Functions:** list, retrieve, delete messages.
    
- Usually **removes messages from the server** after download (configurable).
    
- Does **not support** folder structures or multi-mailbox access in one session.
    
- **Ports**:
    
    - **110** (default, unencrypted)
        
    - **995** (SSL/TLS encrypted)
        

##### Advantages:

- Simple, low server storage requirement.
    
- Offline access after download.

##### Drawbacks:

- Limited functionality — no server-based folder management.
    
- Poor multi-device sync — messages often disappear from server after retrieval.
    

---

#### **IMAP vs POP3 Quick Comparison**

| Feature                 | **IMAP**                      | **POP3**          |
| ----------------------- | ----------------------------- | ----------------- |
| Server-side folders     | ✅                             | ❌                 |
| Multi-device sync       | ✅                             | ❌                 |
| Server storage          | Higher                        | Lower             |
| Connection need         | Always online (or sync later) | Only for download |
| Port (default)          | 143                           | 110               |
| Port (SSL/TLS)          | 993                           | 995               |
| Browse without download | ✅                             | ❌                 |
### Default Configuration

#### IMAP Commands

| **Command**                     | **Description**                                                                                               |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `1 LOGIN username password`     | User's login.                                                                                                 |
| `1 LIST "" *`                   | Lists all directories.                                                                                        |
| `1 CREATE "INBOX"`              | Creates a mailbox with a specified name.                                                                      |
| `1 DELETE "INBOX"`              | Deletes a mailbox.                                                                                            |
| `1 RENAME "ToRead" "Important"` | Renames a mailbox.                                                                                            |
| `1 LSUB "" *`                   | Returns a subset of names from the set of names that the User has declared as being `active` or `subscribed`. |
| `1 SELECT INBOX`                | Selects a mailbox so that messages in the mailbox can be accessed.                                            |
| `1 UNSELECT INBOX`              | Exits the selected mailbox.                                                                                   |
| `1 FETCH <ID> all`              | Retrieves data associated with a message in the mailbox.                                                      |
| `1 CLOSE`                       | Removes all messages with the `Deleted` flag set.                                                             |
| `1 LOGOUT`                      | Closes the connection with the IMAP server.                                                                   |
#### POP3 Commands

|**Command**|**Description**|
|---|---|
|`USER username`|Identifies the user.|
|`PASS password`|Authentication of the user using its password.|
|`STAT`|Requests the number of saved emails from the server.|
|`LIST`|Requests from the server the number and size of all emails.|
|`RETR id`|Requests the server to deliver the requested email by ID.|
|`DELE id`|Requests the server to delete the requested email by ID.|
|`CAPA`|Requests the server to display the server capabilities.|
|`RSET`|Requests the server to reset the transmitted information.|
|`QUIT`|Closes the connection with the POP3 server.|
### Dangerous Settings
Some of these configuration options include:

|**Setting**|**Description**|
|---|---|
|`auth_debug`|Enables all authentication debug logging.|
|`auth_debug_passwords`|This setting adjusts log verbosity, the submitted passwords, and the scheme gets logged.|
|`auth_verbose`|Logs unsuccessful authentication attempts and their reasons.|
|`auth_verbose_passwords`|Passwords used for authentication are logged and can also be truncated.|
|`auth_anonymous_username`|This specifies the username to be used when logging in with the ANONYMOUS SASL mechanism.|
### Footprinting the Service

#### NMAP

**Syntax**:- `sudo nmap <Target IP> -sV -p110,143,993,995 -sC`

#### cURL

**Syntax**:- `curl -k 'imaps://<Target IP>' --user user:p4ssword`

If we also use the `verbose (-v)` option, we will see how the connection is made.

`curl -k 'imaps:<Target IP>' --user cry0l1y3:123 -v`

#### OpenSSL - TLS Encrypted POP3 & IMAP

**Note**:- To interact with IMAP or POP3 over SSL, we can use `openssl`, as well as `ncat`. The commands for this would look like the following:- 

`openssl s_client -connect <Target IP>:pop3s`

`openssl s_client -connect <Target IP>:imaps`