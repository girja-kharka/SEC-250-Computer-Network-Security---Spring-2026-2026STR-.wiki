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

