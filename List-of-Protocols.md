
List the parameter configuration and log message information supported by each protocol.

**Table of Contents**

- [DNS](#dns)
- [DCE/RPC](#dce/rpc)
- [EIP](#eip)
- [Elasticsearch](#elasticsearch)
- [FTP](#ftp)
- [HTTP](#http)
- [IEC 104](#iec-104)
- [Memcached](#memcache)
- [Modbus](#modbus)
- [MQTT](#mqtt)
- [MySQL](#mysql)
- [RDP](#rdp)
- [Redis](#redis)
- [S7](#s7)
- [SMB](#smb)
- [SMTP](#smtp)
- [SNMP](#snmp)
- [SSH](#ssh)
- [Telnet](#telnet)
- [VNC](#vnc)
- [IMAP](#imap)

# SSH
## parameters
| Name           | Type         | Description                                                    | Example value                                           |
| -------------- | ------------ | -------------------------------------------------------------- | ------------------------------------------------------- |
| accounts       | string array | user accounts, each account format: username:password:home:uid | ["root:123455:/root:0", "user1:pass1234:/home/user1:1"] |
| prompt         | string       | shell prompt string                                            | "$ "                                                    |
| server_version | string       | ssh server version string                                      | "SSH-2.0-OpenSSH_7.4"                                   |

## log messages
| Message Name    | Description                  |
| --------------- | ---------------------------- |
| new conn        | new connection incomming     |
| login success   | user login success event     |
| login failed    | user login failure event     |
| execute command | user execution command event |
| client exit     | client exit event            |
| handler error   | connection error event       |

# RDP 
## parameters
| Name        | Type         | Description                                                                      | Example value                   |
| ----------- | ------------ | -------------------------------------------------------------------------------- | ------------------------------- |
| domain_name | string       | rdp server name                                                                  | "DESKTOP"                       |
| accounts    | string array | user accounts, each account format: username:password                            | ["admin:123456", "guest:guest"] |
| sec_layer   | string       | security layer used by the server, supported value: "rdp", "credssp", "auto"     | "auto"                          |
| auth        | boolean      | can anyone view auth info? only works for security layer is "rdp", default:false | false                           |
| image       | string       | the image displayed when user login, relative to the "upload" folder.            | "rdp.jpg"                       |


## log message

| Message Name          | Description                        |
| --------------------- | ---------------------------------- |
| new conn              | new connection incomming           |
| login success         | user login success event           |
| login failed          | user login failure event           |
| credssp login success | successful login event for credssp |
| credssp login failed  | failure  login event for credssp   |
| execute command       | user execution command event       |
| client exit           | client exit event                  |
| handler error         | connection error event             |