## Shadow Format
* `$id$salt$hash$`
* `$id$rounds=xxxx$salt$hash`
* `$1` = MD5
* `$2` = Blowfish
* `$2a`= eksblowfish
* `$5` = SHA-256
* `$6` = SHA-512
* `$y` = YesCrypt

## Unshadow
* Tool that is used to recover passwords, in this lab, we combined the etc_passwd.txt and etc_shadow.txt into one single file (which contains the user info and encrypted passwords). 
* `unshadow etc_passwd.txt etc_shadow.txt > complete.txt`

## JTR (John the Ripper)
* To crack the unshadowed file(s) I did this: `john --wordlist=rockyou.txt complete.txt`
* ISSUE: Forgot to unzip the file, to do so: `gunzip /usr/share/wordlists/rockyou.txt.gz`

## Hashcat
* `hashcat -m 1800 -a 0 -o cracked.txt complete.txt rockyou.txt`


## Cracked Passwords
| Username | Password | Service 
| ------------- | ------------- | --------- |
| bilbo  | Rivendell107  | HTTP
| pippin  | adminPippin  | HTTP
| samwise | RosieRosie | HTTP
| bilbo.baggins  | Frodo2013 | SSH
| peregrin.took  | 28Peregrin  | SSH
| samwise.gamgee | Mallorn79 | SSH
| boromir | BoRomir2000Z | SSH
| galadriel | galadrielarwen111 | SSH
| gandalf.grey | gandalfrockyou| SSH
| frodo| 1Brandywine| http

## Reflection
* While this lab was not considered very difficult, the content and what you can get from it, is very valuable. I didn't think passwords could be cracked this easily, nor did I know about any of these tools before this class. With that being said, I think password generators and managers are very useful and secure in comparison to just remembering your own passwords. 
