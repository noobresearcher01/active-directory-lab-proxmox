# 🖥️ Active Directory Home Lab on Proxmox

![Windows Server](https://img.shields.io/badge/Windows%20Server-2019-0078D4?logo=windows&logoColor=white)
![Windows 10](https://img.shields.io/badge/Windows%2010-Pro-0078D4?logo=windows10&logoColor=white)
![Proxmox](https://img.shields.io/badge/Hypervisor-Proxmox%20VE-E57000?logo=proxmox&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-corp.local-blue)
![Status](https://img.shields.io/badge/Status-Phase%201%20Complete-brightgreen)

A hands-on Active Directory lab built from scratch on Proxmox: one Domain Controller, one domain-joined Windows client, OUs, users, security groups, and a Group Policy Object that is pushed and verified.

This is **Phase 1** of a larger project to **automate Active Directory administration** (see the [Roadmap](#-roadmap)).

---

## Lab Guides

| # | Guide | What it covers |
|---|---|---|
| 1 | [Active Directory Configuration and Installation](docs/01-active-directory-configuration-and-installation.md) | Proxmox network, DC01 and CLIENT01 VMs, static IPs, AD DS, promoting the DC, joining the domain |
| 2 | [Active Directory Tasks: OUs, Users, Groups and GPOs](docs/02-active-directory-tasks.md) | Creating OUs, users, security groups, moving a computer, creating and testing a GPO |

Follow them in order.

---

## Lab Overview

| Component | Details |
|---|---|
| Hypervisor | Proxmox VE |
| Domain Controller | `DC01`, Windows Server 2019 Eval (Desktop Experience) |
| Client | `CLIENT01`, Windows 10 Pro |
| Domain | `corp.local` |
| Forest / Domain functional level | Windows Server 2016 |
| Network | Isolated Linux bridge `vmbr1` (`192.168.100.0/24`) |
| DC01 specs | 2 cores, 1 socket, 4 GB RAM, 60 GB disk |
| CLIENT01 specs | 2 cores, 1 socket, 4 GB RAM, 40 GB disk |
| Snapshot | `Just_Promoted_to_DC` taken on DC01 right after promotion |

### Network plan

| Host | IP Address | Subnet Mask | Gateway | DNS |
|---|---|---|---|---|
| DC01 | `192.168.100.10` | `255.255.255.0` | none | `127.0.0.1` |
| CLIENT01 | `192.168.100.20` | `255.255.255.0` | none | `192.168.100.10` |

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

## Active Directory Structure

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

## Repository Structure

```
.
├── README.md
├── docs/
│   ├── 01-active-directory-configuration-and-installation.md
│   └── 02-active-directory-tasks.md
├── images/
│   ├── images_dc01_config/        # Screenshots for guide 1 (DC01)
│   ├── images_client01_config/    # Screenshots for guide 1 (CLIENT01)
│   └── images_ad_basic_tasks/           # Screenshots for guide 2
├── scripts/                       # PowerShell automation (coming soon)
└── LICENSE
```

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
| Remote Group Policy Update fails with error `8007071a` | The remote push can fail even when the policy works. Restart CLIENT01 or run `gpupdate /force` on it |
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

## ⚠️ Disclaimer

This is an isolated learning lab using evaluation software. Do not reuse these configurations or credentials in production. No real passwords are stored in this repository.

## 📄 License

Released under the [MIT License](LICENSE).

## About
Built by Mohammed Umeruddin (always a curious learner) as part of my journey of understanding and figuring out how system administration works and how does security play a part in it, I will be including many many security and other automation stuff on this project in coming times. If you have any suggestions or would like to chat about security or tech contact me on Linkedin: "https://linkedin.com/in/mohammedumeruddin" 
