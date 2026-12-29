# Active Directory Home Lab

## Goal
Build a small Windows domain in Hyper-V to practice working with servers, clients and Active Directory.

## What I did
1. Created an external virtual switch in Hyper-V.
2. Installed Windows Server 2022 and Windows 11 virtual machines.
3. Added Active Directory Domain Services and promoted the server to a domain controller.
4. Joined the Windows 11 client to the domain.

## Problem I solved
The domain join failed because I entered examlabpractice instead of examlabpractice.com. Entering the full domain name fixed it.

## Screenshots

### Both virtual machines running
![Hyper-V virtual machines](01-hyperv-vms.png)

### Client listed in Active Directory
![Active Directory Computers folder](02-ad-computers.png)

### Windows 11 joined to the domain
![Domain membership](03-domain-joined.png)
