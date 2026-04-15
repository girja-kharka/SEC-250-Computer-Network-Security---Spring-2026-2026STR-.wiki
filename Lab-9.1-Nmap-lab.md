# Deliverable 1: Below, create a table with the options and descriptions of what they do.

<img width="619" height="605" alt="{37549458-7AFC-4DDB-B215-88A7E7499F74}" src="https://github.com/user-attachments/assets/f7936131-136b-4973-9a41-c25a84027a88" />

# Deliverable 2: Fill out the following questions with screenshots for all of the hosts you scanned.

<img width="713" height="445" alt="{13AF8A38-3FDD-45B2-86EC-15D18DC820CC}" src="https://github.com/user-attachments/assets/ef0eb432-eab6-4631-9684-e888f951cb51" />


**What is the IP?**

192.168.2.167

**What ports were open?**

Port 80

**What services were running on open ports?**

Apache httpd 2.4.66 (Debian)

**What is the OS?**

Linux kernel:2.6.32

**How many filtered ports were there?**

999

**How many closed ports were there?**

It says it couldn't find any ;

<img width="485" height="74" alt="{E8C070DA-F23F-4B48-8943-75A2ED4A3FEA}" src="https://github.com/user-attachments/assets/39861f46-8291-4c80-978a-1e6af589d3f8" />

# Deliverable 3: 

**What additional information could you find out about the services the hosts were running?**

I found both pretty much the same.

**What port number do you see, and can anyone else in the class see it? Be sure to include screenshots.**

I see port 5555.

<img width="516" height="411" alt="{29B8B06E-756F-4902-B6EC-1F7C32636832}" src="https://github.com/user-attachments/assets/d4876a7e-0759-46ef-bb91-e694d795227d" />

# Deliverable 4:

**Filter for TCP traffic during your Quick Scan Plus. Do you see a full 3-way handshake on any ports? What does the presence or absence of a handshake tell you about whether a port is open or closed?**

There was a full 3-way handshake on port 80. If there is complete presence of handshake it means that the port is up and running and vice versa. 

**Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using?**

The netcat traffic appear on port 5555 and it appears as a TCP protocol. 

**If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators.**

There might be some unusual sign as incomplete SYN packets and multiple connection attempts on random ports. 


***

# Deliverable 5: Research & Reflection

**From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?**

First security risk would be the open http port which is vulnerable to exploits. Secondly is the exposed netcat port 5555 which be able to grand unauthorized access to the system. And thirdly is the outdated Linux kernel which got many vulnerability and can be exploited. 

**How does network scanning help both attackers and defenders? What does this tell you about regular security audits?**

As for the attackers they scan scan the network for open port services and exploit them and for defenders they can scan the network and proactively fix the issue. 

**What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real world scenario?**

Quick scan plus focuses on fast assessment of a host’s open TCP ports and services and intense scan plus UDP detect services that run on UDP (DNS, SNMP, etc.) and perform deeper security checks.

**Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?**

Filtered port the the ports that is actively being blocked by the firewall, IPS and packet filter. This tells that the particular ports are being intentionally being blocked by the network. 

**Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?**

It is important to only scan networks and systems you have permission to because scanning unallowed networks are considered illegal and the person might face some legal action, fines, criminal charges, and potential network disruption. There for it is best to get explicit permission before hand. 
