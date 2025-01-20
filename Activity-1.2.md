## Chosen Company (Andy, James)
* Hula Lakeside
## Passive Reconnaissance
* This is the act of extracting/gathering information on a target/environment without actually directly interacting with the target (Making use of public data, physical notes, etc)
* This activity we did in class was to practice and try out passive reconnaissance on a company of our choice by using these various tools listed below
## Tools Used
### TheHarvester in Kali
* This tool is used to gather information such as subdomain names, email addresses, hosts, ports, and possibly employee names from various public sources. 
* Command used: TheHarvester -d www.hulalakeside.com -b all
* Output of found information:

![Screenshot 2025-01-20 113313](https://github.com/user-attachments/assets/d6df4abc-22c2-46ee-a007-25be335bb618)

### Metagoofil
* This tool is used to gather information that is made to extract metadata from public documents
* This tool wasn't working properly for us as we were blocked from using it

### Steps in Installing Metagoofil 
* sudo apt-get update
* sudo apt-get install metagoofil
* sudo metagoofil -h (for help)

### Command(s) for Metagoofil
* Making a directory to store files: mkdir metagoo_out
* sudo metagoofil -d (domain you're testing) -t pdf -1 10 -f metagoo_out/mydomainfiles.txt

### Netcraft
* https://sitereport.netcraft.com/
* This site generates reports on websites
![image](https://github.com/user-attachments/assets/9de4dd70-ebc0-4da3-8cec-fb50eb1122bb)


