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
* **conn.log:** Records connection information including, but not limited to the connection source IP and port, the services and protocols used, source packet and response packet size in bytes, connection state, and more.
* **dns.log:** Shows similar information as conn.log, but focuses on DNS service communications. Information included in this log that isn’t included in the conn.log are the DNS queries, as well as their query and response codes, types, names, and classes.
* **files.log:** Extracts content from network traffic and writes as a file. The only entry in my file at the moment is an HTTP packet, and I assume that the information in this entry pertains to the web content. The filename column is blank, so I will have to experiment more with something like FTP to see if I can get more information.
* **http.log:** Contains information relating to HTTP requests and responses. I can see the HTTP version used, the status codes and messages, the request and response body lengths, and more. 
* **ntp.log:** Information related to connections to an NTP server. I assume this is useful information more for troubleshooting a server that may go down, rather than anything relating to offensive security, but I could be wrong. I would mainly use this to make sure my server’s NTP service is operating as it is supposed to be.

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
