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
* The above steps added the path to all the Zeek commands to the $PATH environment variable so that the system will know where to find the commands without having to type `/opt/zeek/bin` every time we want to use Zeek. This is only applicable for using the command as the standard user, not as root (like with sudo). This is because we edited the `.bashrc` file of the standard user (user1), not root.
### Deliverable 1.1
* ![image](https://github.com/user-attachments/assets/c242ab9c-31b2-4f19-86a4-1a6ca9e94458)
## Capturing and Analyzing Network Traffic
### On Ubuntu
* `sudo /opt/zeek/bin/zeek -i ens192 –C -w goad.pcap`
* Generate some traffic by pinging and curling various domains, and perhaps downloading something like the Sysinternals Suite
### Deliverable 2.1
* ![image](https://github.com/user-attachments/assets/aed10c3d-d77a-4a90-8541-a7142f43ec0e)
### Deliverable 2.2
* **conn.log:** 
  * Records connection information including, but not limited to the connection source IP and port, the services and protocols used, source packet and response packet size in bytes, connection state, and more.
* **dce_rpc:**
  * pass
* **dns.log:** 
  * Shows similar information as conn.log, but focuses on DNS service communications. Information included in this log that isn’t included in the conn.log are the DNS queries, as well as their query and response codes, types, names, and classes.
* **kerberos.log:**
  * pass
* **packet_filter.log:** 
  * pass
* **reporter.log:** 
  * pass
* **smb_mapping.log:** 
  * pass

### Deliverable 2.3 (Pulled directly from my SEC-440 Zeek Lab)
* **ts:** The timestamp of the packet
* **uid:** Unique ID given to a packet so that the same packet can be recorded and identified across different Zeek files.
* **id.orig_h:** Originating host IP address
* **id.orig_p:** Originating host port
* **id.resp_h:** Responding host IP address
* **id.resp_p:** Responding host port
* **proto:** Protocol used (TCP/UDP)
* **service:** Application layer protocol used (HTTP, DNS, etc.)
* **duration:** Duration of the connection
* **orig_bytes:** Number of bytes sent by the originating host
* **resp_bytes:** Number of bytes sent by the responding host
* **conn_state:** State of the connection
* **local_orig:** Whether the originator is local (T/F)
* **local_resp:** Whether the responder is local(T/F)
* **missed_bytes:** Number of bytes missed in the connection
* **history:** Connection history indicating state transitions
* **orig_pkts:** Number of packets sent by the originating host
* **orig_ip_bytes:** Number of IP layer bytes sent by the originating host
* **resp_pkts:** Number of packets sent by the responding host
* **resp_ip_bytes:** Number of IP layer bytes sent by the responding host
* **tunnel_parents:** Identifies parent tunnel connections

### On Ubuntu
* `cat conn.log | zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p proto`
### Deliverable 2.4
* ![image](https://github.com/user-attachments/assets/8c222517-af54-44c7-b9d5-ad60343afb4c)
* To add the Unique ID and the Duration to the table, just add those headers to the zeek-cut command options
  * `cat conn.log | zeek-cut uid duration id.orig_h id.orig_p id.resp_h id.resp_p proto`
* ![image](https://github.com/user-attachments/assets/5adbf558-2d82-43d3-b635-ac427cb79ef0)

### Deliverable 2.5
* `cat dns.log |  uid duration id.orig_h id.orig_p id.resp_h id.resp_p proto query answers`
* ![image](https://github.com/user-attachments/assets/7afda773-dff6-4db9-bfe9-bedc371ad9ee)

## Configuring Zeek using ZeekControl
### Deliverable 3.1
* ![image](https://github.com/user-attachments/assets/036d49f8-8eab-4fc2-a889-4d9a4b147d0e)
### Deliverable 3.2
* **Print the disk usage stats**
  * ![image](https://github.com/user-attachments/assets/726b5494-d9a6-4131-8c19-af6ed4fde87b)
* **What scripts are currently loaded**
  * ![image](https://github.com/user-attachments/assets/7fe0d4ff-9ca3-4a8f-8b71-bdca459a8c08)
* **What does the deploy command do**
  * This starts a running packet capture on the zeek node. This will run in the background, unlike the method we used before.
* Where is the zeekbase and zeekscriptdir for Zeek
  * **zeekbase:**
    * ![image](https://github.com/user-attachments/assets/df33da6f-d4f7-4b94-bbc8-614538c16a5b)
  * **zeekscriptdir:** 
    * ![image](https://github.com/user-attachments/assets/14aa1c11-8edb-4792-a25e-d31d921fd160)
* What is the running version of Zeek
  * ![image](https://github.com/user-attachments/assets/39d85b74-9347-4919-affe-c90daa7a95fa)

* Where are the logs of Zeek stored
  * ![image](https://github.com/user-attachments/assets/ba0a85c9-e3fc-450f-88e3-39c8242c87b0)

## Using Zeek Scripts
### Deliverable 4.1
* After running `sudo /opt/zeek/bin/zeek –Cr 2018-05-24-Trickbot-infection-in-AD-environment.pcap extract-all-files.zeek`, the following files were created after parsing data from the pcap file
  * ![image](https://github.com/user-attachments/assets/e95f445a-93cb-4d88-b473-d3518ff5ff46)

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
