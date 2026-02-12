# Stage 1: OSINT

Access the following web pages from your SEC-250 Kali VM

http://192.168.2.103/index.html

http://192.168.2.103/LinkedIn.html

http://192.168.2.103/GitHub.html

Question 1: What version of Apache is this company using? Is it the current version?

**This company uses 2.4.49 version of Apache and this is not the current version.**

<img width="657" height="350" alt="image" src="https://github.com/user-attachments/assets/03e75e79-1c62-4b8a-a32b-590767e6d2c4" />



# Stage 2: Research

Task:
Research Apache vulnerabilities. Find the answer to question number two to move on to the next level. 

Question 2: What CVE is associated with Apache 2.4.49 that allows path traversal? What is path traversal?

* Answer: CVE-2021-41773 Detail -NVD

* CVE-2021-41773

**This vulnerability affects Apache HTTP server 2.4.49 thus allowing path traversal due to improper input validation.**

<img width="1188" height="601" alt="image" src="https://github.com/user-attachments/assets/20623446-2748-44a5-bcae-cc6dd7bb6b56" />



# Stage 3: Threat Intelligence

Task:

Based on your findings, research the following:

Research the Apache vulnerability discovered

Determine what type of attack it enables

Find the MITRE ATT&CK technique ID for **"Exploit Public-Facing Application"**

Question 3: What is the MITRE ATT&CK Technique ID?

**MITRE ATT&CK Technique ID:T1190**

<img width="1189" height="648" alt="image" src="https://github.com/user-attachments/assets/20552345-441c-470c-92c4-7d44bff78b93" />



# Stage 4: Network Discovery

Task:

Using your Kali Linux box, perform a network scan to identify open ports. Use the following syntax for your nmap scan:

**nmap -sV -sC -p- 192.168.2.103**

Question four: What ports are open and what services are running? 

**Port 21 ftp, port 22 ssh, port 80 http were running.**

Research the ports and services. Which service can be used to start a remote session on the target VM?

**Port 22 ssh can be used to start a remote session on the target VM.** 

<img width="645" height="508" alt="image" src="https://github.com/user-attachments/assets/6f225556-4896-4641-b861-5798f5b72409" />



# Stage 5: Find a Username

Task:

During this stage, you are trying to find a username you could use to SSH into a computer at TechNova Solutions. Continue to OSINT them until you find a username that could give us privileges on the target system. It needs to be a user who will likely have privileged credentials. 

Question 5: What is the username of the privileged account? Could any of the other accounts be privileged?

**Sarah Johnson, Mike Chen, Alex Rodriguez, and Dr. Emily Watson cold have privileged account as they are in the leadership team. There might be other privileged account but this is close to all the public information that could be found.**

**Email:**

**sjohnson @technova.local**

**mchen @technova.local**

**arodriguez @technova.local**

**ewatson @technova.local**

<img width="1223" height="300" alt="image" src="https://github.com/user-attachments/assets/45ff3cf2-f26d-41bb-a1a4-adf4e63c2ce9" />



# Stage 6: Encrypted Password

Task: 

One of your friends heard about your mission and slipped you an encrypted password that they believe belongs to the privileged accounts you found:

Cqrwt-Lxuunlc-Yajlcrlju-Knbc-Proc

<img width="1851" height="525" alt="image" src="https://github.com/user-attachments/assets/12486ffb-f3e0-4621-8f28-d9fa7b7c7835" />

Your friend believes this is encrypted with either Atbash or Caesar cipher. Solve for the password.

Question 6: What is the decrypted password?

**Think-Collect-Practical-Best-Gift**



# Stage 7: Put the Clues Together…

Task:

You now have a username, a password, and the IP address of the web server for TechNova Solutions. Use SSH to get into the network. Poke around and see if you find anything interesting regarding the risk level of the Apache vulnerability (think of directories in strange places).

Question 7:  What did you find? Tell the instructor to move to the next stage.

**We found their Business Case for Test Server Retention as shown in the images below which had a lot of information.** 

Hint 1: The IP address was found in stage 1.

Hint 2: The syntax for starting an SSH session from the terminal is ssh **username@ip_address**. For example, luna@172.16.50.5.

Hint 3: Look for hidden things in the web root directory!

<img width="759" height="553" alt="image" src="https://github.com/user-attachments/assets/af971882-c10c-4eb3-80b2-86f3f88dff47" />

<img width="801" height="640" alt="image" src="https://github.com/user-attachments/assets/4ea44efb-0bba-4deb-ae0d-046d5cf3c086" />

<img width="664" height="662" alt="image" src="https://github.com/user-attachments/assets/bcf43393-7e3c-4184-9598-198de18273f1" />



# Reflection

1. Describe the complete attack path you took from initial reconnaissance to gaining SSH access. What were the critical steps?

**Initially we started with the looking up the web page of the company for their current version of Apache, their personal information like the email address, what vulnerabilities their Apache had. After getting all that information we scanned their network through which we s=found that they had their ssh open which could be used to remotely login/enter their network. We already had their email which we got through their web page and with help of one of the people working there we got a admin password through which we got into their system with admin privilege. After that we got into their root directory for any secretive info and found a file containing their company's confidential data.**  

2. If you were TechNova's security team, at which stage do you think you could you have detected this attack? How?

**If I were to be a TechNova's security team I would have detected this attack at the exploitation level/ during the ssh login tries as there were many failed attempts.** 

3. Rate the severity of the Apache 2.4.49 vulnerability on a scale of 1-10. Justify your rating using CVSS scores and business context.

**I would rate it a solid 9 because it got many vulnerability like network attack vector, low attack complexity, near no non privileges required, and high confidentiality impact.** 

4. After reading the risk acceptance form, explain WHY TechNova chose to  keep the vulnerable server running instead of patching immediately.

**In my opinion they chose it keep it the old way because it costs less and they though security teams monitoring weekly is enough. Additionally there were no risk from external threat, as the malicious person would have to get into the system in order to mess things up.** 

5. Do you agree or disagree with TechNova's decision? Support your answer with specific reasoning about business vs. security trade-offs.

**I disagree because it has a high severity/high risk of exploitation, it doesn't require authentication, and exposes sensitive data as they can easily get in the root directory all this can cause public image loss and people will stop investing and believing in the company leading to bankruptcies.**

6. What compensating controls (safety measures) did TechNova put in place to reduce risk while keeping the vulnerable server running?

**They included weekly check-in of logs.** 

7. Are these compensating controls adequate? What additional controls would you recommend?

**No it is not, because an attack could happen anytime, therefore they could have patched the vulnerability as soon as they found it and on top of that they should have also added more authentication process/ apply defense in depth strategy to avoid any attacks.** 

8. Is it ethical for a company to knowingly run vulnerable systems? 

**No it is not as it puts the users at risks.** 

9. Under what circumstances is this acceptable vs. negligent?

**Running a vulnerable system is acceptable if they got strong backups and controls. It is negligent when high severity, exploitable vulnerbility is left without any vigilance and unpatched.** 

10. If TechNova were breached by a real attacker, should the leadership team face legal consequences? Why or why not?

**Yes, because they knowingly left the high severity vulnerability unpatched which could have ended as a loss for both the company and its user especially lossing sensitive data.**  