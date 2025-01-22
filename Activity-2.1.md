## Host Discovery (Worked with James, and got support from Fatima and her group)
* This lab focuses on using different techniques to discover hosts, and the way we did was through pings and different variations of executing pings. 
### Commands 
* `#!bin/bash
for ip in $(seq 2 50);
do 
      ping -c 1 0.2 10.0.5.$ip | grep "64 bytes from" | awk '{print $4}' | tr -d ':'
done`
* `#!bin/bash
fping -ga 10.0.5.2 10.0.5.50 2>/dev/null >> sweep2.txt`
* `#!bin/bash
sudo nmap -sn -r 10.0.5.2-50 | awk "/Nmap scan report for/ {print $5} ' >> sweep3.txt`

### Reflection
* I haven't always been the best at scripting, and had some trouble creating these bash scripts. At first, my scripts didn't work due to the syntax/spacing of my code. I made great use of awk to get rid of the unnecessary text in my output
