# DVWA_VAPT-Penetration-Testing
We will use DVWA (Damn Vulnerable Web Application) as the intentionally vulnerable application and conduct testing in an isolated local lab.
Project: DVWA – Web Application VAPT

1. Project objectives
- Install and configure DVWA.
- Identify common web application vulnerabilities.
- Perform manual security testing.
- Understand vulnerability exploitation in a controlled environment.
- Document evidence with screenshots.
- Recommend security fixes and mitigations.
- Prepare a professional VAPT report.
2. Tools and technologies
Tool	Purpose
DVWA	Vulnerable web application
Kali Linux	Security testing environment
Docker	DVWA deployment
Burp Suite Community	Intercepting HTTP requests
OWASP ZAP	Web vulnerability scanning
Nmap	Port and service discovery
Browser Developer Tools	HTTP request inspection

Supporting screenshots required
I will structure the report around these evidence screenshots:
---
**Screenshot ID	Evidence**
---
SS-01	DVWA installation and configuration ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/K1.png)
SS-02	DVWA login page ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/Active.png)  ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/K3.png)  ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/K4.png) ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/Active.png)
SS-03	DVWA security level configuration  ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/WelcomePageDVWA.png) ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/DB-ActivityDVWA.png) ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/DB-ActivityDVWA.png)
SS-04	Nmap scan results                  ![App Demo]()   
SS-05	Burp Suite HTTP interception       ![App Demo]((https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/Burp%20Suite.png))
SS-06	SQL Injection testing              ![App Demo]((https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/SQL%20Injection.png))
SS-07	Reflected XSS testing              ![App Demo]((https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/XSS.png))
SS-08	Stored XSS testing                 ![App Demo]((https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/CMD%20XSS2.png))
SS-09	Command Injection testing          ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/Command-Injection.png)
SS-10	File Upload testing                ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/fileupload.png)
SS-11	OWASP ZAP scan results             ![App Demo](https://github.com/Suyash1035/DVWA_VAPT-Penetration-Testing-/blob/main/ZAP.png)
SS-12	Final vulnerability summary        ![App Demo]()

Final VAPT report structure
Your final report will contain:
1. Cover Page
2. Executive Summary
3. Project Objectives
4. Scope and Rules of Engagement
5. Lab Environment and Architecture
6. Tools and Methodology
7. Vulnerability Assessment Results
8. Proof of Concept (PoC) Evidence
9. Risk Rating – Critical, High, Medium, Low
10. Remediation Recommendations
11. Retesting Results
12. Conclusion
13. Screenshot Appendix

---
**GitHub project structure**
DVWA-Web-Application-VAPT/
│
├── README.md
├── Documentation/
│   ├── VAPT_Final_Report.pdf
│   ├── Executive_Summary.pdf
│   └── Methodology.md
│
├── Screenshots/
│   ├── Installation/
│   ├── Reconnaissance/
│   ├── SQL_Injection/
│   ├── XSS/
│   ├── Command_Injection/
│   ├── File_Upload/
│   └── ZAP_Scan/
│
├── Vulnerability_Findings/
│   ├── Vulnerability_Register.xlsx
│   └── Remediation.md
│
└── Lab_Setup/
    ├── docker-compose.yml
    └── Setup_Guide.md
---

Step 1 — Install Docker
    sudo apt update
    sudo apt install -y docker.io docker-compose-plugin

    sudo systemctl enable --now docker
    sudo usermod -aG docker $USER

  Log out and back in.

    
Step 2 — Deploy DVWA

Extract the GitHub ZIP, open its Lab_Setup folder, and copy the Docker Compose file and .env.example into your working directory.

cp .env.example .env
nano .env

docker compose up -d
docker compose ps

Step 3 — Open DVWA
 http://127.0.0.1:4280


 ---
 
 ---
 GitHub portfolio
Suggested repository name:

DVWA-Web-Application-VAPT

Suggested resume project description:
Web Application Vulnerability Assessment & Penetration Testing (DVWA)
- Deployed an isolated DVWA testing environment using Kali Linux, VirtualBox and Docker.
- Practiced identifying common web vulnerabilities, including SQL Injection, XSS, Command Injection and File Inclusion.
- Used Nmap, Burp Suite and OWASP ZAP for reconnaissance and application security testing.
- Documented test procedures, evidence, risk assessments and remediation recommendations in a structured VAPT report.

---

