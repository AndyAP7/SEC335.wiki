## Commands
### Nmap
* `sudo nmap -Pn --open -p 53 10.0.5.0/24 -oG dns-servers2.txt`
* `sudo nmap --dns-servers 10.0.5.22 -sL 10.0.5.1-254 | awk '$5 ~ /sh,*ire.org/ {print $5, $6}'`

### Zone Transfer
* `dig @(nameserver) + short NS (domain)`

* `dig axfr @(nameserver) (domain) > (text file)`
* `cat zt.txt | grep -E '([0-9]{1,3}\.){3}[0-9]{1,3}' | awk {'print $1","$5'} | grep -v ";"`


## Reflection
* In this lab, I learned about more ways to use tools I've been previously introduced to before. As well as new ones, a reverse lookup with Nmap is something I've never done before, as well as Zone transfers. Zone transfers present you with a lot of information on hostnames and IP's. Tools that I've used, I didn't know could be used in such a way until now. 