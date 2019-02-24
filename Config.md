The default PATH of the configuration file is ~ /.lssh.conf.This is a sample at configuration file.

### Basic Setting

```
[server.ServerName1]
addr = "192.168.0.101"                 # server address
port = "22"                            # port number
user = "user"                          # connect user
user = "password"                      # connect password
note = "this is a test. password auth" # test

[server.ServerName2]
addr = "192.168.0.102"                 # server address
port = "22"                            # port number
user = "user"                          # connect user
key = "/path/to/key"                   # connect private key path
note = "this is a test. key auth"      # test

[server.ServerName3]
addr = "192.168.0.103"                 # server address
port = "22"                            # port number
user = "user"                          # connect user
key = "/path/to/key"                   # connect private key path
keypass = "password"                   # private key passphrase
note = "this is a test. key auth"      # test

```

### Include server config file

### Logging terminal log

### [ssh,http,socks5] Proxy server settings

### User local bashrc file

### (Sample) Change terminal profile(or terminal background,front color)

