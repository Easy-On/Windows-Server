# Lab: Storage migration

## Required VMs

* A domain controller (VN1-SRV5 or VN1-SRV1)
* VN1-SRV4
* VN1-SRV7
* VN1-SRV8
* VN1-SRV10
* CL1
* CL2

## Setup

1. On **CL1**, sign in as **ad\Administrator**.

1. On **CL2**, sign in as **ad\Administrator**.

1. On **CL1**, disable all network adapters on **VN1-SRV10** except **VNet1**.

    [Enabling or disabling network adapters](../General/Enabling-or-disabling-network-adapters.md)

If you skipped the practice [Install prerequisites for file serving](../Practices/Install-prerequisites-for-file-serving.md), on CL1, run ````C:\LabResources\Solutions\New-Shares.ps1````.

## Introduction

Adatum wants to migrate shares to a different server to reduce the number of servers.

## Exercises

1. [Migrating shares](#exercise-1-migrating-shares)
1. [Verify the migration](#exercise-2-verify-the-migration)

## Exercise 1: Migrating shares

1. On **CL1**, enable the incoming firewall rules **File and Printer Sharing (SMB-In)**, **Netlogon Service (NP-In)**, **Windows Management Instrumentation (DCOM-In)**, and **Windows Management Instrumentation (WMI-In)** on the destination server **VN1-SRV7**.

    [Enabling Windows Firewall rules](../General/Enabling-Windows-Firewall-rules.md)

1. On **CL1**, install the feature **Storage Migration Service** (```SMS```) on the orchestration server **VN1-SRV8**.

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

1. On **CL1**, create the migration job **MigrationJob1** with the source type **Windows servers and clusters** on **VN1-SRV8**. Use the credentials of **ad\\Administrator**, do not include administrative shares, and do not migrate from failover clusters. Add **VN1-SRV10** as source device and scan it.

    [Inventorying servers with Storage Migration Service](../General/Inventorying-servers-with-Storage-Migration-Service.md)

1. On **CL1**, transfer the data of the job **MigrationJob1** to the existing destination server **VN1-SRV7**. Use the credentials of **ad\\Administrator**. Map the source volume **D:** to the destination volume **C:** and use the validation method **CRC64**.

    [Transferring data with Storage Migration Service](../General/Transferring-data-with-Storage-Migration-Service.md)

1. On **CL1**, cut over the job **MigrationJob1** to the new server. Use the stored credentials and map the network adapter **VNet1** of the source server to the network adapter **VNet1** of the destination server. Configure the following IP settings for **VNet1** of the source server.

    | Setting    | Value         |
    |------------|---------------|
    | IP address | 10.1.1.81     |
    | Subnet     | 255.255.255.0 |
    | Gateway    | 10.1.1.1      |

    [Cutting over to a new server with Storage Migration Service](../General/Cutting-over-to-a-new-server-with-Storage-Migration-Service.md)

## Exercise 2: Verify the migration

1. On **VN1-SRV10**, verify the computer name and the IP addresses, and shut down the computer.

    [Viewing the computer name and IP addresses of a server](../General/Viewing-the-computer-name-and-IP-addresses-of-a-server.md)

    > What is the computer name of former VN1-SRV10? It is a random name starting with WIN-.

    > Which IP address does VNet1 have? It is the IP address you defined in the previous exercise.

    > Which IP address do SAN1 and SAN2 have? They are configured as DHCP clients.

    [Shutting down a server](../General/Shutting-down-a-server.md)

1. On **VN1-SRV7**, sign in as **ad\\Administrator** and verify the computer name and the IP addresses of the network adapters.

    [Viewing the computer name and IP addresses of a server](../General/Viewing-the-computer-name-and-IP-addresses-of-a-server.md)

    > What is the computer name of former VN1-SRV7? It is VN1-SRV10.

    > What are the IP addresses of the network adapters? VNet1 has 10.1.1.80.

1. On **CL1**, verify the permissions of the share **\\\\VN1-SRV10\\Finance** and open the share.

    [Viewing the permissions of a folder](../General/Viewing-the-permissions-of-a-folder.md)

    > What are the permissions on the shares? Beyond entries for CREATOR OWNER, SYSTEM, and Administrators, Finance Read has Read & execute and Finance Modify has Modify permissions.

    > What is the content of the shares? It is the same as throughout other labs.

If time permits, repeat the last step for the other shares.
