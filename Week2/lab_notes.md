Week 2 Lab Notes – Windows & Ubuntu Server VM Installation

Part 1 – Windows Server VM

1.1 VM Creation

| VM Name | Windows_Server |

| Type | Microsoft Windows |

| Version | Windows Server 2022 (64-bit) |

| Edition | Standard Evaluation (Desktop Experience) |

| RAM | 4096 MB |

| CPU Cores | 2 |

| Disk Type | VDI, Dynamically Allocated |

| Disk Size | 50 GB |

| Network Adapter | NAT |


1.2 Installation Steps
1. Booted the VM from the attached Windows Server 2022 ISO.
2. Language to install screen— Microsoft Server Operating System Setup prompted for:
   - Language to install: English (United States)
   - Time and currency format: English (United States)
   - Keyboard or input method: US
3. Operating system selection screen— chose the edition to install from the list:
   - Windows Server 2022 Standard Evaluation
   - Windows Server 2022 Standard Evaluation (Desktop Experience) ← selected
   - Windows Server 2022 Datacenter Evaluation
   - Windows Server 2022 Datacenter Evaluation (Desktop Experience)

   Selected the Desktop Experience edition (Standard) since it installs the full Windows GUI environment rather than Server Core.
4. Applicable notices and license terms screen — reviewed the Microsoft Software License Terms and diagnostic data notice, checked "I accept the Microsoft Software License Terms," and clicked Next.
5. Installation type screen — selected "Custom: Install Windows only (advanced)".
6. Disk selection screen — installed to the 50 GB unallocated drive (created new partition automatically).
7. Set Administrator password screen — entered password matching lab requirements (p@ssw0rd123).
8. First login — logged in as Administrator, confirmed desktop loaded successfully.

1.3 Login Credentials
- Username: `Administrator`
- Password: `p@ssw0rd123`

---

Part 2 – Ubuntu Server VM

2.1 VM Creation

| VM Name | Ubuntu_Server |

| Type | Linux |

| Version | Ubuntu (64-bit) |

| RAM | 2048 MB |

| CPU Cores | 2 |

| Disk Type | VDI, Dynamically Allocated |

| Disk Size | 30 GB |

| ISO Used | ubuntu-22.04-live-server-amd64.iso |

| Network Adapter | NAT |


2.2 Installation Steps
1. Language selection screen — chose "English" from the list of installer languages.
2. Choose the type of installation screen — selected "Ubuntu Server" (the default install with a curated set of packages), as opposed to "Ubuntu Server (minimized)". Left "Search for third-party drivers" unchecked.
3. Guided storage configuration screen — selected "Use an entire disk" (VBOX_HARDDISK, local disk 30.000G) and checked "Set up this disk as an LVM group". LUKS encryption was left unchecked.
4. Profile configuration screen — entered:
Your name: admin
Your server's name: ubuntu-server
Pick a username: ubuntuadmin (used instead of admin since Ubuntu reserves that username by default)
Password: set and confirmed (P@ssw0rd123) 
5. SSH Setup screen — checked "Install OpenSSH server" so the Ubuntu VM would be reachable via SSH for later labs.

2.3 Login Credentials
- Username: `ubuntuadmin` *(used instead of `admin` — Ubuntu reserves the `admin` username by default, so a slight variation was required)*
- Password: `p@ssw0rd123`
