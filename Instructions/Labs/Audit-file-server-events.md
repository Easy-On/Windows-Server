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
1. [Use a global audit policy](#exercise-2-use-a-a-global-audit-policy)

## Exercise 1: Audit access to a folder

1. [Create a group policy object](#task-1-create-a-group-policy-object)
1. [Edit the audit policy in the group policy object](#task-2-edit-the-audit-policy-in-the-group-policy-object) to enable auditing object access and policy change
1. [Apply the group policy object to file servers](#task-3-apply-the-group-policy-object-to-file-servers) by creating an organizational unit, linking the group policy object to the OU and moving VN1-SRV10 into the OU.
1. [Enable auditing of read access](#task-4-enable-auditing-of-read-access) on D:\Shares\Finance
1. [Create auditing events](#task-5-create-auditing-events) by accessing files in the Finance share
1. [View auditing events](#task-6-view-auditing-events) on VN1-SRV10

    > Which event IDs are associated with file access?

    > Can you identify the file, Pia accessed?

### Task 1: Create a group policy object

Perform this task on CL1.

1. Create the group policy object **Custom Computer Audit Object Access**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

### Task 2: Edit the audit policy in the group policy object

Perform this Task on CL1.

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: ad.adatum.com**, **Domains**, **ad.adatum.com**, and click **Group Policy Objects**.
1. In the context-menu of **Custom Computer Audit Object Access**, click **Edit**.
1. In Group Policy Management Editor, under **Computer Configuration**, expand **Policies**, **Windows Settings**, **Security Settings**, **Local Policies** and click **Audit Policy**.
1. Double-Click **Audit object access**.
1. In Audit object access Properties, activate the checkboxes **Define these policy settings**, **Success**, and **Failure**, and click **OK**.
1. In **Group Policy Object Management Editor**, double-Click **Audit policy change**.
1. In Audit policy change Properties, activate the checkboxes **Define these policy settings** and  **Success**, and click **OK**.
1. Close **Group Policy Management Editor**.

### Task 3: Apply the group policy object to file servers

Perform this task on CL1.

1. In the domain **ad.adatum.com**, create the organizational unit **Devices**. In **Devices**, create the organizational unit **Servers**. In **Servers**, create the organizational unit **File Servers**.

    [Creating organizational units](../General/Creating-organizational-units.md)

1. Link the group policy object **Custom Computer Audit Object Access** to the organizational unit **File Servers**.

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. Move the computer **VN1-SRV10** to the organizational unit **File Servers**.

    [Moving computers to an organizational unit](../General/Moving-computers-to-an-organizational-unit.md)

1. Update the group policy on **VN1-SRV10**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

### Task 4: Enable auditing of read access

Perform this task on CL1.

1. On **D:\Shares\Finance** on **VN1-SRV10**, which is available as **\\\\VN1-SRV10\\Finance**, enable auditing of successful read operations for **Everyone**, applied to this folder, subfolders, and files.

    * Principal: **Everyone**
    * Type: **Success**
    * Permissions: **Read & execute**, **List folder contents**, and **Read**

    [Configuring auditing on a folder](../General/Configuring-auditing-on-a-folder.md)

### Task 5: Create auditing events

Perform this task on CL2.

1. In **File Explorer**, navigate to **\\\\VN1-SRV10\\Finance**.
1. Open a file.

### Task 6: View auditing events

Perform this task on CL1.

1. On **VN1-SRV10**, view the events from the **Security** log with the event IDs **4663** and **4656**.

    [Viewing events on Windows Server](../General/Viewing-events-on-Windows-Server.md)

    > Can you identify the file, Pia accessed?

## Exercise 2: Use a a global audit policy

1. [Edit the group policy object](#task-1-edit-the-group-policy-object) and enable auditing of deletes for all files and folders
1. [Create auditing events](#task-2-create-auditing-events) by deleting a file in the Finance share
1. [View auditing events](#task-3-view-auditing-events)

    > Can you identify the file, Pia deleted?

### Task 1: Edit the group policy object

Perform this task on CL1.

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: ad.adatum.com**, **Domains**, **ad.adatum.com**, and click **Group Policy Objects**.
1. In the context-menu of **Custom Computer Audit Object Access**, click **Edit**.
1. In Group Policy Management Editor, under **Computer Configuration**, expand **Policies**, **Windows Settings**, **Security Settings**, **Local Policies** and click **Security Options**.
1. In the right pane, double-click **Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings**.
1. In Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings Properties, active the checkbox **Define this policy setting**, click **Enabled** and click **OK**.
1. In **Group Policy Management Editor**, under **Computer Configuration**, expand **Policies**, **Windows Settings**, **Security Settings**, In the left pane, under **Security Settings**, expand **Advanced Audit Policy Configuration**, **Audit Policies** and click **Object Access**.
1. In the right pane, double-click **Audit File System**.
1. In Audit File System Properties, activate the checkboxes **Configure the following audit events**, **Success**, and **Failure**, and click **OK**.
1. In **Group Policy Management Editor**, under **Audit Policies**, click **Global Object Access Auditing**.
1. In the right pane, double-click **File system**.
1. In File system Properties, activate the checkbox **Define this policy setting** and click **Configure**.
1. In Advanced Security Settings for Global File SACL, click **Add**.
1. In Auditing Entry for Global File SACL, click the link **Select a principal**.
1. In Select User, Computer Service Account, or Group, under **Enter the object name to select**, type **EveryOne** and click **OK**.
1. In **In Auditing Entry for Global File SACL**, in **Type**, ensure **Success** is selected.
1. Under Permissions, deactivate all checkboxes except **Delete subfolders and files** and **Delete**.
1. Click **OK**.
1. In **Advanced Security Settings for Global File SACL**, click **OK**.
1. In **File system Properties**, click **OK**.
1. Close **Group Policy Management Editor**.
1. Update the group policy on **VN1-SRV10**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

### Task 2: Create auditing events

Perform this task on CL2.

1. In **File Explorer**, navigate to **\\\\VN1-SRV10\\Finance**.
1. Delete a file.

### Task 3: View auditing events

Perform this task on CL1.

1. On **VN1-SRV10**, view the events from the **Security** log with the event ID **4663**.

    [Viewing events on Windows Server](../General/Viewing-events-on-Windows-Server.md)

    > Can you identify the file, Pia deleted?
