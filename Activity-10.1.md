## Linux Permissions
### Command to find SUID programs
* `find / -perm -u=s -type f 2>/dev/null`

### Command to find World Writable
* `find /etc -type f -perm /o+w 2>/dev/null`
