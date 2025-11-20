# 🛡️ Active Directory Home Lab (Windows Server + Windows 10)

This project is a simple and practical **Active Directory Home Lab** built to understand identity management, domain administration, and Windows enterprise environments.  
The setup includes a **Windows Server as the Domain Controller** and a **Windows 10 client joined to the domain**, with users, groups, and basic policies configured.

---

## 🚀 1. Lab Overview

**Components used:**
- **Windows Server (Domain Controller)**
- **Windows 10 Workstation (Domain-joined)**
- **Active Directory Domain Services (AD DS)**
- **DNS (installed automatically with AD)**
- **Basic Group Policies**

This setup simulates a small enterprise environment.

---

## 🏰 2. Domain Controller Configuration

### ✔ Windows Server Setup
- Installed **Active Directory Domain Services**
- Created a new forest/domain  
  Example:
  - Promoted Server to Domain Controller  
- DNS configured automatically during AD DS installation

---

## 👥 3. Active Directory Users & OUs

Created a simple AD structure:

### **Organizational Units (OUs):**
- **Admins**
- **Users**
- **IT**
- **HR**

### **Users Created:**
- A normal domain user (example: *test.user*)
- Admin-level user (example: *your admin account*)

### **Groups Created (optional):**
- IT Support
- HR Staff
- Admins

This structure helps simulate user management and access control.

---

## 🖥️ 4. Joining Windows 10 to the Domain

Steps followed:
1. Set DNS on the Windows 10 machine to the Domain Controller's IP  
2. Joined the domain:
3. Restarted system and logged in using the domain user
4. Verified domain join using:
whoami
systeminfo | findstr /i domain

---

## 🔐 5. Group Policy Configuration (Basic)

Configured simple but realistic Group Policies:

### ✔ Password Policy  
- Enforced complexity  
- Minimum length  
- Lockout rules

### ✔ User Restrictions  
- Disabled guest account  
- Set login restrictions for normal users

### ✔ Optional GPO applied  
- Desktop wallpaper  
- Blocked access to Control Panel  
- Hide Run/Task Manager (for Users OU)

These demonstrate understanding of enterprise policy management.

---

## 📊 6. Validation & Testing

Verified:
- Domain login from Windows 10
- GPOs applied properly using:
gpupdate /force
gpresult /r
- DNS name resolution between server and client
- User access restrictions

---

## 🎯 7. Key Skills Demonstrated

- Active Directory installation & configuration  
- Windows Server management  
- Creating and managing users, groups, and Organizational Units  
- Basic Group Policies (security + restrictions)  
- Domain join troubleshooting  
- Understanding enterprise identity environment  

---

## 📝 Summary

This AD lab provides hands-on experience in:  
✔ Identity & Access Management  
✔ Windows Administration  
✔ Enterprise user/group structure  
✔ Group Policy configuration  
✔ Domain networking  
✔ Foundational Blue Team knowledge  

This project replicates a real corporate environment at a small scale and demonstrates core skills required for SOC, SysAdmin, and security roles.

---
