# Lab: Audit file server events

## Required VMs

* VN1-SRV1
* VN1-SRV10
* CL1

## Setup

1. On **CL1**, sign in as **ad\\Administrator**.

1. On **CL2**, sign in as **ad\\Pia**.

## Introduction

Because of regulatory requirements, Adatum needs to audit all read operations on finance files. Furthermore, Adatum wants to audit delete operations on all files on any share of the file servers.

## Exercises

1. [Audit access to a folder](#exercise-1-audit-access-to-a-folder)
1. [Use a global audit policy](#exercise-2-use-a-global-audit-policy)

## Exercise 1: Audit access to a folder

1. On **CL1**, create the group policy object **Custom Computer Audit Object Access**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

1. On **CL1**, in the group policy object **Custom Computer Audit Object Access**, enable auditing of success and failure for **Audit object access** and of success for **Audit policy change**.

    [Configuring audit policy in a group policy object](../General/Configuring-audit-policy-in-a-group-policy-object.md)

1. On **CL1**, in the domain **ad.adatum.com**, create the organizational unit **Devices**. In **Devices**, create the organizational unit **Servers**. In **Servers**, create the organizational unit **File Servers**.

    [Creating organizational units](../General/Creating-organizational-units.md)

1. On **CL1**, link the group policy object **Custom Computer Audit Object Access** to the organizational unit **File Servers**.

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. On **CL1**, move the computer **VN1-SRV10** to the organizational unit **File Servers**.

    [Moving computers to an organizational unit](../General/Moving-computers-to-an-organizational-unit.md)

1. On **CL1**, update the group policy on **VN1-SRV10**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

1. On **CL1**, enable auditing of successful read operations on **D:\\Shares\\Finance** on **VN1-SRV10**, which is available as **\\\\VN1-SRV10\\Finance**. Use the principal **Everyone**, the type **Success**, apply it to this folder, subfolders, and files, and audit the permissions **Read & execute**, **List folder contents**, and **Read**.

    [Configuring auditing on a folder](../General/Configuring-auditing-on-a-folder.md)

1. On **CL2**, in **File Explorer**, navigate to **\\\\VN1-SRV10\\Finance** and open a file.

1. On **CL1**, view the events with the IDs **4663** and **4656** from the **Security** log on **VN1-SRV10**.

    [Viewing events on Windows Server](../General/Viewing-events-on-Windows-Server.md)

    > Which event IDs are associated with file access?

    > Can you identify the file, Pia accessed?

## Exercise 2: Use a global audit policy

1. On **CL1**, in the group policy object **Custom Computer Audit Object Access**, force the audit policy subcategory settings to override the category settings and enable auditing of success and failure for the subcategory **Audit File System**.

    [Configuring advanced audit policy in a group policy object](../General/Configuring-advanced-audit-policy-in-a-group-policy-object.md)

1. On **CL1**, in the group policy object **Custom Computer Audit Object Access**, configure global object access auditing for the file system. Audit successful **Delete subfolders and files** and **Delete** operations of **Everyone**.

    [Configuring global object access auditing](../General/Configuring-global-object-access-auditing.md)

1. On **CL1**, update the group policy on **VN1-SRV10**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

1. On **CL2**, in **File Explorer**, navigate to **\\\\VN1-SRV10\\Finance** and delete a file.

1. On **CL1**, view the events with the ID **4663** from the **Security** log on **VN1-SRV10**.

    [Viewing events on Windows Server](../General/Viewing-events-on-Windows-Server.md)

    > Can you identify the file, Pia deleted?
