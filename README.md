# NETWORKWALKS-MOHAMMEDSUFIYANAHMED-B084H-WK4-MEDIROZA-HOSPITAL-PENETRATION-TESTING-REPORT
MEDIROZA HOSPITAL PENETRATION TESTING REPORT 

Week 4 Project | CYBERSECURITY | NETWORKWALKS
🚧 Project Details


Field	Details
Pentester Mohammed Sufiyan Ahmed
Program/Batch	Networkwalks-B084
Date	03 December, 2026
Project Type	Black-box Pentest
Client Name	Mediroza General Hospital
Scope	Full black-box penetration test. Identify vulnerabilities, exploit them to demonstrate real impact, and document all findings in a professional report
Rules	Testing limited to the target domain (https://medirozahospital.com) only. No social engineering. No denial of service. No testing outside agreed scope.
Authorization	Written authorization was provided by the client to conduct security testing on their web infrastructure.

⚠️ NOTE: This project is conducted in a controlled environment for educational purposes only. These techniques must never be applied to any system without explicit written permission from the owner.

Project overview
This is a detailed penetration testing report of Mediroza Hospital web infrastructure covering four  distinct phases:

Phase 1️⃣: Involves attacking the website and finding three  confidential PDF lab reports of patients.

Phase 2️⃣: Involves Cracking the encryption on all three  retrieved files from the Hospitals website.

Phase 3️⃣: Involves Finding critical data exposure on the client server.

Phase 4️⃣: A detailed Penetration Testing Report was written.

🎯 1. Liability Disclaimer
The activities documented in this report were conducted strictly on systems and devices for which prior written authorization was obtained, or on personally owned hardware. The contents of this document are intended strictly for educational and research purposes. The instructor, author, and Networkwalks assume no liability for the misuse or misapplication of this knowledge; all subsequent actions taken by the reader are their sole responsibility. Unauthorized system access constitutes a criminal offense in most jurisdictions, regardless of whether data or systems are damaged, and can result in severe legal penalties, significant fines, career impact (employment termination), and a permanent criminal record.

⚒️ 2. Tools Used and Purpose
Tools Used	Purpose
cURL	Sending HTTP requests and reviewing web-server responses
Networkwalks Hash Calculator	Extracting PDF password hashes
Networkwalks Password Cracker	Testing PDF password hashes against wordlists
QPDF	Decrypting password-protected PDFs after password recovery in Kali
ExifTool	Reading hidden metadata from PDFs in Kali
Wget	Downloading files from the web server in the controlled test
ChatGPT	Converting raw SQL data into readable tables during analysis

🔎 3. Findings
3.1 Phase 1 — Accessing The Hospital Site
I. Username enumeration
Enumeration was performed to know if there is a pre-existing username and password on the patients login page. The patient login page returned different error messages for an unknown username and an incorrect password. Several passwords were inputted initially, along the line, admin was also inputted and it generated a different error message from the previously inputted usernames signifying that admin already existed.

SQL injection login bypass: The warning sign below confirms that the username and password field is vulnerable and can be bypassed.
Milestone1-3-homepage
After authentication bypass, three patient Pathology Reports were available to be downloaded (all password protected).
milestone1-4-my lab report milestone1-5-patients report 1 2 3
II. Reconnaissance
Reconnaissance was performed against the https://medirozahospital.com domain using a Kali Linux tool: curl https://medirozahospital.com.

HTTP headers leak the web server, caching stack and hidden endpoints. Attackers read headers to fingerprint the stack and find entry points without even loading the full page.

HOW ATTACKERS USE THIS:
Further reconnaissance identified /old in robots.txt using curl https://medirozahospital.com/robots.txt. This reveals those areas of the site that the hospital do not want the public eye or an attacker to see. That is, paths that were not visible through normal navigation on the website.

Milestone1-2-curl medizora sql
3.2 Phase 2 — Cracking the pdf Encrypted patient files
I. Networkwalks hash calculator and password cracker:
To access the patients reports in the three folders downloaded, I used the Networkwalks password cracker and hash calculator provided by my instructor

milestone 2-pdf report 2 hash error
A wordlist called JTR containing more passwords was downloaded and uploaded to the Networkwalks password cracker

milestone 2-pdf report-jtr txt password cracked pdf report3
3.2 Phase 3 — Finding critical data exposure on the client server.
Qpdf for decrypting password-protected PDF files after cracking

Exiftool for reading hidden metadata from PDF files

report3
3.2 Phase 4 — Finding critical data exposure on the client server.
Report is attached below

MEDIROZA GENERAL HOSPITAL.pdf 

📌 Project Information
Project Details	Information
1️⃣ Program Name	Cybersecurity Program at Networkwalks
2️⃣ Week	04
3️⃣ Project:	MEDIROZA GENERAL HOSPITAL - Penetration Testing Report
4️⃣ Repository:	GitHub

               👤 Author
            Mohammed Sufiyan Ahmed
   Cybersecurity Intern | Networkwalks | Batch B084



