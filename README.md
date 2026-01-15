# 🛡️ Configuring Preventive Controls for Administrative Shares

![Badge](https://img.shields.io/badge/Network%20Security-Access%20Control%20%7C%20Least%20Privilege-blue?style=for-the-badge)

📄 **Full Lab Report:**  
👉 [Click here to open the complete lab report](https://github.com/Pelumi-Johnson/Configuring-Preventive-Controls-for-Administrative-Shares-/blob/main/Name_%20Pelumi%20Johnson%20%20%20Date_%20January%2015%2C%202026%20%20%20Institution_%20PerScholas%20%20Lab%20Title_%20Configuring%20Preventive%20Controls%20for%20Administrative%20Shares%20%20%20%20Objective%20%20%20The%20objective%20of%20this%20lab%20was%20to%20configure%20and%20test%20preve.pdf)

## 📌 Project Overview
Per Scholas hands-on security lab focused on identifying improper access to sensitive administrative shares and implementing preventive controls. This project demonstrates applying the **principle of least privilege**, correcting excessive permissions, and validating access restrictions through real-world testing.

---

## 🧠 Program Information
- **Institution:** Per Scholas  
- **Lab Title:** Configuring Preventive Controls for Administrative Shares  
- **Date:** January 15, 2026  

---

## 🎯 Objective
Configure and test preventive access controls on an administrative network share by identifying improper access, applying least privilege, and validating that non-administrative users are restricted from sensitive certificate enrollment resources.

---

## 🧰 Tools & Environment
- uCertify Virtual Lab  
- Windows Server 2019 (DC10 – Domain Controller)  
- Windows Client Machine (PC10)  
- Computer Management Console  
- SMB File Sharing  
- Domain User Accounts (Administrator & Non-Admin)  

---

## 🔍 Lab Walkthrough

### 👤 Step 1: Validate Access as a Non-Admin User
- Logged into **PC10** using the non-administrative user **Rene**
- Opened File Explorer and accessed: `\\10.1.16.1\CertEnroll`
- Successfully viewed certificate-related files intended only for administrators  
- Confirmed excessive permissions and a clear security risk

### 🛂 Step 2: Log In as Administrator
- Signed out of the non-admin session
- Logged into **DC10** using the domain administrator account
- Prepared to modify share permissions with elevated privileges

### 🗂️ Step 3: Review Share Configuration
- Opened **Computer Management**
- Navigated to **Shared Folders → Shares**
- Located the **CertEnroll** administrative share
- Identified the **Everyone** group with active permissions

### ✂️ Step 4: Remove Excessive Permissions
- Opened **CertEnroll Properties**
- Removed the **Everyone** group from share permissions
- Avoided explicit deny rules to prevent unintended access issues

### ✅ Step 5: Confirm Administrative Access
- Verified **Administrators** group retained required access
- Ensured administrative functionality remained intact

### 🔄 Step 6: Re-Test as Non-Admin User
- Signed out of the administrator account
- Logged back into **PC10** as **Rene**
- Attempted to access: `\\10.1.16.1\CertEnroll`
- Received **Network Error – Access Denied**
- Confirmed preventive control was effective

---

## 📊 Results
- Identified unauthorized access to sensitive administrative data  
- Corrected administrative share permissions  
- Blocked non-administrative access to CertEnroll  
- Preserved administrator-only access  
- Successfully implemented and validated a preventive control

---

## 🧾 Conclusion
This project demonstrates a complete access-control lifecycle from identifying excessive permissions to enforcing corrective controls and validating enforcement. By restricting administrative shares based on role requirements, the **principle of least privilege** was upheld, reducing the risk of unauthorized access to critical security resources.

---

## 🔑 Key Takeaways
- Always test access using a non-privileged account first  
- Restrict administrative shares to required roles only  
- Removing broad permissions is safer than using explicit deny rules  
- Preventive controls must always be validated after implementation
