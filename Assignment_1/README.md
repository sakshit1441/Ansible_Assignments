# Ansible Assignment 1 – UserManager

## Project Management System

## Overview

This assignment demonstrates the implementation of a **comprehensive user and project management system** using **Ansible**.
With adhoc commands for **team creation, advanced user management, directory structures, security permissions, and sudo access** across multiple servers.

---

## Technologies Used

* Ansible
* Linux (Ubuntu)
* SSH
* Inventory-based host management

---

## Repository Structure

```text
.
├── Question.txt
└── README.md
```

---

### 🔹 inventory.ini

Defines target hosts and global variables:

```ini
[all]
server1 ansible_host=56.155.117.196

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=/home/sakshi/ansible_3.pem
ansible_python_interpreter=/usr/bin/python3
```

---

## Assignment Requirements & Implementation

### A️ Team Structure

✔ Development Team → `dev-team`

✔ DevOps Team → `devops-team`

✔ Admin Group → `admin-group`
## 📸 Screenshot


---

### B️ Advanced User Management

✔ 3 users per team (Total: 9 users)

✔ Custom UID starting from **2000**

✔ Different login shells per team

## 📸 Screenshots
Dev Team:



DevOps Team:


Admin Team:



✔ Password expiry policies enforced

## 📸 Screenshots
Dev Team:

DevOps Team:
  

  
Admin Team:



✔ Sudo access provided to selected teams

## 📸 Screenshots


---

### C️ Advanced Directory Structure

✔ Personal workspace for each user

## 📸 Screenshot

✔ Team collaboration directories

## 📸 Screenshot


✔ Project directories:

* `WebApp`
* `API`
* `Mobile`

## 📸 Screenshots

✔ Shared resources directory (all teams access)

## 📸 Screenshot


✔ Archive directory (read-only access)

## 📸 Screenshot

---

Conclusion
----
This assignment helped in understanding how Ansible ad-hoc commands can be used effectively to manage users, groups, directories, and permissions on Linux systems.

By completing all tasks with ad-hoc commands , it improved command-level knowledge and confidence in automation.

Overall, the assignment provided hands-on experience with real-world system administration using Ansible ad-hoc commands.



