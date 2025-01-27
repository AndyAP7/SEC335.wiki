## Nmap
* `sudo nmap -p 3389 10.0.17.21` (For port scanning against RDP port) (3389 is RDP tcp port)
* `sudo nmap -sV -p 3389 10.0.17.21` (For version detection)
* `sudo nmap -A -p 3389 10.0.17.21` (Aggressive Scan)
* `sudo nmap -p 1-6000 10.0.17.21` (For port range)
* `sudo nmap -sV -O -sC -p 3389 10.0.17.21` (For version detection, script scanning, OS detection)


### How to enable RDP on Windows
* Go to the control panel
* System and Security
* Allow remote access
* Turn on remote services

## Reflection
* This week covered a lot of different methods to scan, and what each command focuses on. Labs and assignments went very well, I didn't struggle too much at all. It was cool to discover more about Nmap, and its functions. I've been exposed to Nmap previously, but I've never gone in-depth with Nmap. Now I know more about Nmap's potential as a tool. 