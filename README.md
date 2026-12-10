# Ubuntu SMB File Server Lab

## Overview

For this project, I wanted to get some hands-on experience with Linux and networking instead of just reading about how everything works.

I used an Ubuntu VM in VirtualBox to set up a basic file server that I could access from my Windows PC. I also created different user accounts and permissions to test who could access the shared folder and who couldn't.

Most of this was new to me, so part of the project involved figuring out how the network connections worked and troubleshooting a few problems along the way.

## Tools Used

- **Windows 11** - My main computer
- **Ubuntu 24.04 LTS** - Virtual machine running the file server
- **Oracle VirtualBox** - Used to run Ubuntu
- **Samba** - Allows Windows and Linux to share files using SMB
- **UFW** - Ubuntu's firewall

## Setup & Security

I configured two network adapters in VirtualBox: **NAT** for internet access and **host-only** for a private connection between Windows and Ubuntu.

After that, I did the following:

- Created a shared folder on Ubuntu.
- Set up an authorized user (`labuser`) and security group (`smbusers`).
- Configured folder permissions to restrict access to authorized users.
- Required a username and password to connect to the share.
- Restricted Samba to the private network.
- Enabled UFW and allowed SMB traffic on TCP port 445 through the host-only connection.

## Testing

Once everything was configured, I tested whether it worked as expected.

| Test | Result |
|---|---|
| Windows could reach Ubuntu over the private network | Passed |
| Authorized user could access the shared folder | Passed |
| File created from Windows appeared on Ubuntu | Passed |
| Unauthorized Linux user couldn't read the file | Passed |
| Unauthorized Samba user was denied access | Passed |
| File sharing still worked after enabling the firewall | Passed |

### Test screenshots

**Authorized access.** I connected from Windows and opened the shared folder containing my test file.

![Windows File Explorer showing the test file on the Ubuntu share](screenshots/windows-smb-share-access.png)

**Unauthorized access.** Windows showed “Access is denied” when I tried to connect with a test account outside the allowed group.

![Windows Command Prompt showing the unauthorized SMB connection was denied](screenshots/smb-unauthorized-access-denied.png)

Additional evidence:

- [Linux file permission test](screenshots/linux-file-permissions-test.png)
- [Samba listening on port 445](screenshots/samba-port445-listening.png)
- [Ubuntu firewall rule for SMB](screenshots/ubuntu-ufw-firewall-rules.png)

## Problems I Ran Into

A few things didn't go smoothly during setup.

Ubuntu initially had trouble loading its desktop, which led me to investigate the logs, update Ubuntu, and adjust VirtualBox's display settings.

I also had to troubleshoot a disconnected network adapter and correct a mistake I made when setting folder permissions.

Working through these problems gave me some useful experience troubleshooting Linux and virtual machines.

## What I Learned

This project helped me understand how file sharing works between Windows and Linux, how permissions control access, and why it's important to test security settings after making changes.

It was also good practice working with Linux commands and getting more comfortable using the Terminal.
