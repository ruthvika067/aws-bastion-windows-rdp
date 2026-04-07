# AWS Bastion Host with Private Windows Server (RDP Access)

## 📌 Project Overview

This project demonstrates a secure AWS architecture where a Windows Server is deployed in a private subnet and accessed using a Bastion Host in a public subnet via Remote Desktop Protocol (RDP).

## 🏗️ Architecture

* VPC: MyVPC
* Public Subnet: Bastion Host (t3.micro)
* Private Subnet: Windows Server (t3.micro)

**Access Flow:**
Local Machine → Bastion Host (Public IP) → Windows Server (Private IP)

---

## ⚙️ Services Used

* Amazon EC2
* Amazon VPC
* Remote Desktop Connection (RDP)

---

## 🚀 Implementation Steps

1. Created a VPC named **MyVPC**
2. Created two subnets:

   * Public Subnet (for Bastion Host)
   * Private Subnet (for Windows Server)
3. Launched Bastion Host EC2 instance:

   * Instance type: t3.micro
   * Enabled public IP
4. Launched Windows Server EC2 instance:

   * Instance type: t3.micro
   * Placed in private subnet
5. Configured Security Groups:

   * Bastion Host:

     * Allow SSH (Port 22) from my IP
   * Windows Server:

     * Allow RDP (Port 3389) from Bastion Host
6. Generated and downloaded `.pem` key pair
7. Connected using Remote Desktop:

   * Entered Bastion Host Public IP
   * Accessed Windows Server using Private IP

---

## 🔐 Security Configuration

* Windows Server is deployed in a private subnet (no direct internet access)
* Only Bastion Host is exposed to the public internet
* RDP access is restricted through security groups

---

## 🖼️ Screenshots

<img width="2383" height="1045" alt="Screenshot 2026-04-07 161714" src="https://github.com/user-attachments/assets/5ca8cee2-c092-4be8-8313-76dff11966ea" />

<img width="1182" height="503" alt="Screenshot 2026-04-07 161653" src="https://github.com/user-attachments/assets/9234ed81-1d52-4846-81b7-61505210c2b8" />

---<img width="1221" height="502" alt="Screenshot 2026-04-07 161746" src="https://github.com/user-attachments/assets/f0df9ad2-8e6f-4734-9748-7f299a419fb8" />


## 📂 Project Structure

```
aws-bastion-windows-rdp/
│── README.md
│── setup-steps.md
│── security-groups.md
│── architecture-diagram.png
└── screenshots/
```

---
## 🎥 Project Demo Video

Watch the full implementation here:
https://youtu.be/MrabPJ_gIcE?si=lCJUYHrLFE8s7z97

## ⚠️ Important Notes

* Do NOT upload `.pem` key files
* Do NOT expose credentials or sensitive data

---

## 🎯 Outcome

Successfully implemented a secure AWS setup to access a private Windows EC2 instance using a Bastion Host and RDP.

---

