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
### Deliverable 2.1:
* ![{BBC172C6-F58E-442B-B6BF-476F751AB308}](https://github.com/user-attachments/assets/b8790326-cd74-4d16-ad95-f8165ca52ef7)
### Deliverable 2.2:
* ![{601D91EB-B523-40E4-957E-69AE9288FB7D}](https://github.com/user-attachments/assets/06d79c51-4d93-4645-b633-ec541cff982e)
### Deliverable 2.3:
* ![{7FA6D660-201C-45CC-93BE-C3F2F1EDE3B2}](https://github.com/user-attachments/assets/91bf1f90-2341-49bc-8e0a-cec706542552)


