# 🏰 Vulnerable Active Directory Lab

[![Windows Server](https://img.shields.io/badge/Windows-Server%202016-blue.svg)](#)
[![Windows 10](https://img.shields.io/badge/Windows-10-lightblue.svg)](#)
[![Security](https://img.shields.io/badge/Status-Lab%20Environment-orange.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> A custom-built **Active Directory lab** with intentional misconfigurations to practice **enumeration, attacks, and privilege escalation** in a safe, isolated environment.

---

## 📜 Overview
This AD lab was created for **pentesting practice** and **proof-of-concept (POC)** demonstrations of common Active Directory attacks.  

**Lab Setup:**
- **Domain Controller**: `HYDRA-DC` (Windows Server 2016)
- **Client 1**: `SPIDERMAN` (Windows 10, domain-joined)
- **Client 2**: `THEPUNISHER` (Windows 10, domain-joined)

---

## 🖥️ Lab Architecture
```plaintext
[ HYDRA-DC (Server 2016, Domain Controller) ]
        |
        +-- [ SPIDERMAN (Win10 Client) ]
        |
        +-- [ THEPUNISHER (Win10 Client) ]
```

**Domain Name:** `hydra.lab`

**IP Range:** `192.168.x.x`

---

## 🎯 Intentional Vulnerabilities

- Weak password policies

- SMB signing disabled

- Unpatched OS versions

- Over-privileged user accounts

- Kerberoastable service accounts

- LAPS not configured

- Default shares enabled

---

## ⚙️ Tools & Techniques to Practice

- Enumeration: `ldapsearch`, `rpcclient`, `enum4linux`, `BloodHound`

- Exploitation: `Pass-the-Hash`, `Pass-the-Ticket`, `Kerberoasting`, `DCSync`

- Post-Exploitation: Privilege escalation, lateral movement

- Defense Bypass: AV evasion, log clearing

---

## 🚀 Setup Instructions

- Install Windows Server 2016 & Windows 10 in VirtualBox/VMware

- Promote the server to a Domain Controller

- Join clients to the domain

- Configure vulnerabilities as per the list above

- Take snapshots for easy reset

---
## 📌 Disclaimer

⚠ For educational and research purposes only.
Run in a controlled, isolated network. Do not connect this lab to the internet.


--- 

## 📚 References

Harmj0y – AD Attack & Defense

SpecterOps – Active Directory Tradecraft

Microsoft Docs – Active Directory Domain Services
