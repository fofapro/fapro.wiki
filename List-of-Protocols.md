
List all supported parameter settings of each protocol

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

# SSH

| Parameter name | Description                                                    | Example value                                           |
| ----           | ----                                                           | ----                                                    |
| accounts       | user accounts, each account format: username:password:home:uid | ["root:123456:/root:0", "user1:pass1234:/home/user1:1"] |
| prompt         | shell prompt string                                            | "$ "                                                    |
| server_version | ssh server version string                                      | "SSH-2.0-OpenSSH_7.4"                                   |

