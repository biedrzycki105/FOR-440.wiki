## Installing Zeek
### On Ubuntu
* Install Zeek
```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null
sudo apt update
sudo apt install zeek-6.0
```
* Make a directory to keep all traffic
```
mkdir ~/traffic
```
* Add to the end of your `~/.bashrc` file
```
PATH=$PATH:/opt/zeek/bin
export PATH
```
* The above steps added the path to all the Zeek commands to the $PATH environment variable so that the system will know where to find the commands without having to type `/opt/zeek/bin` every time we want to use Zeek
### Deliverable 1.1
* ![image](https://github.com/user-attachments/assets/c242ab9c-31b2-4f19-86a4-1a6ca9e94458)
## Capturing and Analyzing Network Traffic
### On Ubuntu
* `sudo /opt/zeek/bin/zeek -i ens192 –C -w goad.pcap`
* Generate some traffic by pinging and curling various domains, and perhaps downloading something like the Sysinternals Suite
### Deliverable 2.1
* ![image](https://github.com/user-attachments/assets/aed10c3d-d77a-4a90-8541-a7142f43ec0e)
### Deliverable 2.2
### Deliverable 2.3
### Deliverable 2.4
### Deliverable 2.5
## Configuring Zeek using ZeekControl
### Deliverable 3.1
### Deliverable 3.1
## Using Zeek Scripts
### Deliverable 4.1
### Deliverable 4.2
### Deliverable 4.3
## Traffic Analysis using Zeek & Friends!
### Deliverable 5.1
### Deliverable 5.2
### Deliverable 5.3
### Deliverable 5.4
## Reflection
## Traffic Analysis using Zui
### Deliverable 7.1
### Deliverable 7.2
### Deliverable 7.3
