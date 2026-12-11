# 🖥️ Active Directory Home Lab on Proxmox

![Windows Server](https://img.shields.io/badge/Windows%20Server-2019-0078D4?logo=windows&logoColor=white)
![Windows 10](https://img.shields.io/badge/Windows%2010-Pro-0078D4?logo=windows10&logoColor=white)
![Proxmox](https://img.shields.io/badge/Hypervisor-Proxmox%20VE-E57000?logo=proxmox&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-corp.local-blue)
![Status](https://img.shields.io/badge/Status-Phase%201%20Complete-brightgreen)

A hands-on Active Directory lab built from scratch on Proxmox: one Domain Controller, one domain-joined Windows client, OUs, users, security groups, and a Group Policy Object that is pushed and verified.

This is **Phase 1** of a larger project to **automate Active Directory administration** (see the [Roadmap](#-roadmap)).

---

## Table of Contents

- [Lab Overview](#-lab-overview)
- [What You Will Learn](#-what-you-will-learn)
- [Part 1: Build the Lab Infrastructure](#part-1-build-the-lab-infrastructure)
- [Part 2: Active Directory Administration](#part-2-active-directory-administration)
- [Results](#-results)
- [Troubleshooting](#-troubleshooting)
- [Roadmap](#-roadmap)
- [Key Takeaways](#-key-takeaways)

---

## Lab Overview

| Component | Details |
|---|---|
| Hypervisor | Proxmox VE |
| Domain Controller | `DC01`, Windows Server 2019 Eval (Desktop Experience) |
| Client | `CLIENT01`, Windows 10 Pro |
| Domain | `corp.local` |
| Network | Isolated Linux bridge `vmbr1` (`192.168.100.0/24`) |
| DC01 specs | 2 cores, 1 socket, 4 GB RAM, 60 GB disk |

### Network plan

| Host | IP Address | Subnet Mask | Gateway | DNS |
|---|---|---|---|---|
| DC01 | `192.168.100.10` | `255.255.255.0` | none | `127.0.0.1` |
| CLIENT01 | `192.168.100.20` | `255.255.255.0` | none | `192.168.100.10` |

### Final AD structure

```
corp.local
└── Departments
    ├── HR
    │   ├── jbravo (Johnny Bravo)   → member of Managers
    │   ├── Managers (Global Security Group)
    │   └── CLIENT01 (computer)     → HR Login Message GPO applies
    └── ITSupport
        ├── mjane (Mary Jane)       → member of HelpDesk
        └── HelpDesk (Global Security Group)
```

---

## What You Will Learn

- Creating an isolated virtual network in Proxmox
- Installing Windows Server 2019 with VirtIO drivers
- Promoting a server to a Domain Controller (new forest)
- Configuring static IPs and DNS for a domain
- Joining a client machine to a domain
- Creating OUs, users, and security groups
- Creating, linking, and testing a GPO

---

## Part 1: Build the Lab Infrastructure

### 1.1 Create the isolated lab network (Proxmox)

1. In Proxmox go to **Host → Network → Create → Linux Bridge**.
2. Name it `vmbr1`. This is an internal network so the lab does not collide with the host or other projects.

![Create vmbr1](images/01-proxmox-network.png)

### 1.2 Create the DC01 virtual machine

1. Download the [Windows Server 2019 ISO](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2019) and upload it to Proxmox storage.
2. Download the [VirtIO drivers ISO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/?C=M;O=D) and upload it as well.
3. Click **Create VM** and use these settings:

| Setting | Value |
|---|---|
| Name | `DC01` |
| Start at boot | ✅ Enabled |
| OS | Windows Server 2019 ISO |
| Cores / Sockets | 2 / 1 |
| Memory | 4096 MB |
| Disk | 60 GB |
| Network bridge | `vmbr1` |

![DC01 VM details](images/02-dc01-vm-details.png)

### 1.3 Install Windows Server 2019

1. Boot the VM and choose **Windows Server 2019 Standard Evaluation (Desktop Experience)**.
2. When the installer shows **no disks**, this is expected. Click **Load driver**, browse to the VirtIO ISO, and select the driver for your version (`2k19`).
3. Finish the install and set a **strong Administrator password**. Store it in a password manager.
4. After first boot, open the VirtIO CD and run the guest tools installer, then restart. Without it, many drivers will be missing.

![Server Manager](images/03-server-manager.png)

### 1.4 Configure networking and rename the server

1. **Network and Sharing Center → Change adapter settings → Ethernet → Properties → IPv4 → Properties**
2. Set: IP `192.168.100.10`, mask `255.255.255.0`, gateway empty, DNS `127.0.0.1`.
3. **Server Manager → Local Server → Computer name → Change** and rename to `DC01`, then restart.

### 1.5 Install AD DS and promote to Domain Controller

1. **Manage → Add Roles and Features** and select **Active Directory Domain Services** (add the required features), then install.
   > If the checkbox shows "not installed", restart once and try again.
2. Click the warning flag and choose **Promote this server to a domain controller**.
3. Select **Add a new forest** with root domain `corp.local`.
4. Set a **DSRM password** (Directory Services Restore Mode) and store it securely.
5. Keep the remaining options at default and install. The server reboots automatically.

**Take a Proxmox snapshot** of DC01 at this point. It is a clean baseline you can roll back to.

### 1.6 Build CLIENT01

1. Create a Windows 10 Pro VM on Proxmox using the same process as DC01, on bridge `vmbr1`. When asked for a local account name, use anything (I used `SysLab_user`).
2. Set a static IPv4 config: IP `192.168.100.20`, mask `255.255.255.0`, **DNS `192.168.100.10`** (the DC). The client must use the DC as its DNS server or it cannot find or join the domain.
3. Rename the PC to `CLIENT01` and restart.
4. Join the domain: **About → Rename this PC (advanced) → Change → Domain → `corp.local`**, then restart.

> If you get a "domain doesn't exist" error, restart DC01 and try again.

![Domain joined](images/04-client-joined-domain.png)

---

## Part 2: Active Directory Administration

All steps are done on **DC01** via **Server Manager → Tools → Active Directory Users and Computers**.

### 2.1 Create Organizational Units

OUs organize users, groups, and computers into logical containers.

1. Right-click `corp.local` → **New → Organizational Unit** → name it `Departments` (leave *Protect container from accidental deletion* checked).
2. Under `Departments`, create two sub-OUs: `HR` and `ITSupport`.

![OUs created](images/05-ous.png)

### 2.2 Create user accounts

| OU | First name | Last name | Logon name |
|---|---|---|---|
| HR | Johnny | Bravo | `jbravo` |
| ITSupport | Mary | Jane | `mjane` |

Set a temporary password that meets the domain complexity requirements and tick **User must change password at next logon**.

![Create user](images/06-create-user.png)

### 2.3 Create security groups

Right-click the OU → **New → Group**.

| OU | Group name | Scope | Type |
|---|---|---|---|
| HR | `Managers` | Global | Security |
| ITSupport | `HelpDesk` | Global | Security |

![Security groups](images/07-groups.png)

### 2.4 Add users to groups

1. Double-click the user → **Member Of** tab → **Add...**
2. Type the group name → **Check Names** → **OK** → **Apply** → **OK**

Result: `jbravo` is in `Managers` and `mjane` is in `HelpDesk`.

![Group membership](images/08-membership.png)

### 2.5 Move CLIENT01 into the HR OU

GPOs that target computers only apply when the computer object is inside the linked OU.

1. In ADUC open **Computers**, right-click `CLIENT01` → **Move...**
2. Select **HR** under `Departments`.

### 2.6 Create, link, and push a GPO

1. **Server Manager → Tools → Group Policy Management**
2. Expand **Forest: corp.local → Domains → corp.local**, right-click the **HR** OU, and choose **Create a GPO in this domain, and Link it here...**
3. Name it `HR Login Message`.
4. Right-click the GPO → **Edit** and navigate to:
   `Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options`
5. Configure:

| Policy | Value |
|---|---|
| Interactive logon: Message title for users attempting to log on | `HR Notice` |
| Interactive logon: Message text for users attempting to log on | `This system is for HR use only` |

6. Right-click the **HR** OU → **Group Policy Update** to push the policy to computers in the OU.

![GPO editor](images/09-gpo-edit.png)

### 2.7 Test the GPO

1. Power on or restart `CLIENT01`.
2. Press **Ctrl + Alt + Del**. The login banner should appear.

![Login message](images/10-login-banner.png)

> If it does not appear, run `gpupdate /force` on CLIENT01 and restart.

---

## ✅ Results

- [x] Isolated lab network created in Proxmox
- [x] DC01 promoted to Domain Controller for `corp.local`
- [x] CLIENT01 joined to the domain
- [x] OU structure created (Departments → HR, ITSupport)
- [x] Users and security groups created and linked
- [x] GPO created, linked to HR, and verified on CLIENT01

---

## Troubleshooting

| Problem | Fix |
|---|---|
| No disk visible during Windows install | Load the VirtIO storage driver from the VirtIO ISO |
| "Domain doesn't exist" when joining | Check CLIENT01's DNS points to `192.168.100.10`, then restart DC01 |
| AD DS checkbox shows "not installed" | Restart the server and try again |
| GPO banner not showing | Confirm CLIENT01 is in the HR OU, run `gpupdate /force`, restart |
| Missing drivers or devices | Install the VirtIO guest tools and restart |

---

## Roadmap

This lab is the manual foundation for an **Active Directory automation project**. Planned next steps:

- [ ] Automate OU, user, and group creation with **PowerShell**
- [ ] Bulk user onboarding from a CSV file
- [ ] Automate DC01 and CLIENT01 provisioning
- [ ] Add more GPOs (password policy, drive mappings, software restrictions)
- [ ] Add file shares with group-based permissions
- [ ] Document a user offboarding workflow

<details>
<summary>Preview: the same OU, user, and group setup in PowerShell</summary>

```powershell
Import-Module ActiveDirectory

New-ADOrganizationalUnit -Name "Departments" -Path "DC=corp,DC=local"
New-ADOrganizationalUnit -Name "HR"          -Path "OU=Departments,DC=corp,DC=local"
New-ADOrganizationalUnit -Name "ITSupport"   -Path "OU=Departments,DC=corp,DC=local"

New-ADGroup -Name "Managers" -GroupScope Global -GroupCategory Security `
            -Path "OU=HR,OU=Departments,DC=corp,DC=local"

$pw = Read-Host -AsSecureString "Temporary password"
New-ADUser -Name "Johnny Bravo" -GivenName "Johnny" -Surname "Bravo" `
           -SamAccountName "jbravo" -UserPrincipalName "jbravo@corp.local" `
           -Path "OU=HR,OU=Departments,DC=corp,DC=local" `
           -AccountPassword $pw -ChangePasswordAtLogon $true -Enabled $true

Add-ADGroupMember -Identity "Managers" -Members "jbravo"
```

</details>

---

## Key Takeaways

- OUs are for **organization and policy targeting**; groups are for **permissions**.
- GPOs only apply to objects inside the OU they are linked to.
- A domain-joined client must use the **Domain Controller as its DNS server**.
- Proxmox **snapshots** make lab experiments safe and repeatable.

---

## Repository Structure

```
.
├── README.md
├── images/          # Screenshots used in the guide
├── scripts/         # PowerShell automation (coming soon)
├── LICENSE
└── .gitignore
```

## ⚠️ Disclaimer

This is an isolated learning lab using evaluation software. Do not reuse these configurations or credentials in production. No real passwords are stored in this repository.

## 📄 License

Released under the [MIT License](LICENSE).

## About
Built by Mohammed Umeruddin (always a curious learner) as part of my journey of understanding and figuring out how system administration works and how does security play a part in it, I will be including many many security and other automation stuff on this project in coming times. If you have any suggestions or would like to chat about security or tech contact me on Linkedin: "https://linkedin.com/in/mohammedumeruddin" 
