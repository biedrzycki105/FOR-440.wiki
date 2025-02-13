# The Art of the Dragon
## Setup
* Download the `injection_tools.7z` and `7z.exe` files onto the Kali box and spin up a web server to allow GOAD-DC01 to download those files.
```
cd /home/vagrant/Public
sudo python3 -m http.server 80
```
* Install 7z onto the DC and extract the injection tools.
* Edit the `C:\Windows\System32\drivers\etc\hosts` file with `notepad.exe` to include the entry `192.168.56.50     simlab.local`
* Save the file and verify connectivity to simlab.local via the 192.168.56.50 address
### Deliverable 1.1:
* ![{2F62FC95-01AA-49CB-9631-B91C5362177A}](https://github.com/user-attachments/assets/78293b8a-74b2-46c0-9f38-75234969c760)
