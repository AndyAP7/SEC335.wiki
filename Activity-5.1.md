## Cewl
* `sudo cewl -d 1 http://10.0.5.21/bios/samwise | egrep '^[A-Z]' >> samwise.small.txt`
* `sudo cewl -d 1 http://10.0.5.21/bios/pippin | egrep '^[A-Z]' >> pippin.small.txt`
* `sudo cewl -d 1 http://10.0.5.21/bios/bilbo| egrep '^[A-Z]' >> bilbo.small.txt`
* `sudo cewl -d 1 http://10.0.5.21/bios/frodo | egrep '^[A-Z]' >> frodo.small.txt`

## Rsmangler
* `rsmangler --file samwise.small.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output samwise.mangled.txt`
* `rsmangler --file pippin.small.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output pippin.mangled.txt`
* `rsmangler --file bilbo.small.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output bilbo.mangled.txt`
* `rsmangler --file frodo.small.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output frodo.mangled.txt`



