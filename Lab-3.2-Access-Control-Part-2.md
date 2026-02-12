# Deliverable 1: Answer the following questions

1. What does "Inbound connections" show for each profile (Domain, Private, Public)?

* For all three domains, private, and public all say that, “Inbound connections that do not match the rule are blocked.”

2. What is the default behavior… block or allow?

* Blocked. 

3. Why might this default make sense from a security perspective?

* It makes sense from a security perspective because you don’t want anything to happen to the system that is not intended and you as a security person are trying to stop with the rules. 

***

# Deliverable 2: Take a screenshot showing your custom firewall rules list

<img width="616" height="442" alt="image" src="https://github.com/user-attachments/assets/79adb29a-e5a0-4f6d-870e-58e472fe7bb3" />

***
# Deliverable 3: Take a screenshot of a failed RDP session for your neighbors.

<img width="613" height="256" alt="image" src="https://github.com/user-attachments/assets/864a333e-ca13-404a-adb5-39de30725054" />


***
# Deliverable 4: Take a screenshot of a failed ping from the blocked IP address.

<img width="618" height="251" alt="image" src="https://github.com/user-attachments/assets/a35ed44c-676a-4b93-8fda-202f78d57461" />


***
# Deliverable 5: Create an Attack Timeline (well, what would be an attack timeline if we had been attacked…). Fill in entries for:

* **All web access attempts (successful and blocked)**

<img width="1008" height="310" alt="image" src="https://github.com/user-attachments/assets/27cdc8c5-07ac-49a1-b3f4-197ce82debdd" />

* **All RDP attempts (successful and failed)**

* Failed login attempt from neighbor 1.

<img width="936" height="608" alt="image" src="https://github.com/user-attachments/assets/269f0d72-aa73-4374-a25f-66544b611ab3" />

<img width="934" height="566" alt="image" src="https://github.com/user-attachments/assets/ed28d4d0-2028-42ce-b9a5-00b5ac2772db" />

* Successful login attempt from neighbor 2.

<img width="925" height="314" alt="image" src="https://github.com/user-attachments/assets/6c3c561e-fc39-4927-a105-8e6bc14453ab" />

<img width="935" height="260" alt="image" src="https://github.com/user-attachments/assets/35181add-b106-40a1-a890-ab8b4ae0a2d7" />


***
# Deliverable 6: Answer these analysis questions

1. What activity shows up in IIS logs but NOT in Event Viewer?

* In IIS logs it shows the record of website request like **GET /, /web1.html, and /favicon.ico** from client IPs show up in the IIS log but it doesn't in event viewer. 

2. What activity shows up in Event Viewer but NOT in IIS logs?

* In event viewer we can see failed login attempts through filtering the logs using **Event ID 4625** and successful login attempt using the **Event ID 4624**, not only that we can see full detail like **Date and Time, Source Network Address (the IP trying to connect), Logon Type (Type 3 or Type 5 = Network Login), Account Name (username used)**.


3. Which neighbor's blocked web attempts appear in your logs? Why?

* Neighbor 2 web attempts were blocked because of the firewall rule where it blocked port 80. To explain in a detailed way from my understanding neighbor 2 send a requests to IIS first which recorded the time, IP address and the status and after all that the firewall rule blocks the connection through which he cannot log into the web site and we can see the log in the IIS. 

4. If you saw 50 Event ID 4625 entries in 2 minutes, what would that indicate?

* If there was 50 Event ID of 4625 in 2 minutes it could probably indicate brute force/ password cracking attack.

5. How many failed login attempts before you'd investigate?

* I would most likely investigate after 5-10 login if it happened in or within 2-4 minutes(short period of time).  
