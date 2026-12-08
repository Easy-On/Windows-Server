# Lab: Dynamic Access Control

## Required VMs

* VN1-SRV1
* VN1-SRV10
* CL1
* CL2

## Setup

1. On **CL1**, sign in as **ad\Administrator**.
1. On **CL2**, sign in as **ad\Administrator**.
1. On **VN1-SRV10**, sign in as **ad\Administrator**.

## Introduction

Adatum wants to use dynamic access control to streamline permissions and fulfill GDPR requirements. First, you have to enable the support for claims for the Kerberos protocol. Then you will grant permissions to files in a share based on user and device properties. Furthermore, to demonstrate the dynamic nature, you will grant permissions based on file resource properties, which could be assigned using File Server Resource Manager. Finally, you will grant permissions based on a Central Access Policy, which can be applied to any share on any server.

## Known issues

In [Exercise 3: Manage access based on device properties does not work as expected, Task 3: Verify access to the share from authorized computer](#task-3-verify-access-to-the-share-from-authorized-computer), Claire will not have access to the share. This seems to be a bug which is discussed under <https://learn.microsoft.com/en-us/answers/questions/77378/dynamic-access-control-(dac)-user-claims-work-devi>. It is recommended to skip exercise 3.

## Exercises

1. [Enable support for claims](#exercise-1-enable-support-for-claims)
1. [Manage access based on user properties](#exercise-2-manage-access-based-on-user-properties)
1. [Manage access based on device properties](#exercise-3-manage-access-based-on-device-properties)
1. [Manage access based on file resource properties](#exercise-4-manage-access-based-on-file-resource-properties)
1. [Manage access using a Central Access Policy](#exercise-5-manage-access-using-a-central-access-policy)

## Exercise 1: Enable support for claims

1. [Enable claims support for domain controllers](#task-1-enable-claims-support-for-domain-controllers)
1. [Enable claims support for clients](#task-2-enable-claims-support-for-clients)

### Task 1: Enable claims support for domain controllers

Perform this task on CL1.

1. Create the group policy object **Custom Computer claims support kdc enable** and link it to the organizational unit **Domain Controllers**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. Configure KDC support for claims, compound authentication, and Kerberos armoring as **Supported** in the group policy object.

    #### Group Policy Management Editor

    1. Open **Group Policy Management**.
    1. In Group Policy Management, expand Forest: **ad.adatum.com**, **Domains**, **ad.adatum.com**, and click **Group Policy Objects**.
    1. In the context menu of **Custom Computer claims support kdc enable**, click **Edit**.
    1. In Group Policy Management Editor, under **Computer Configuration**, expand **Policies**, **Administrative Templates**, **System**, and click **KDC**.
    1. In the right pane, double-click **KDC support for claims, compound authentication and Kerberos armoring**.
    1. In KDC support for claims, compound authentication and Kerberos armoring, click **Enabled** and ensure that, under **Claims, compound authentication for Dynamic Access Control and Kerberos armoring options**, **Supported** is selected, then click **OK**.
    1. Close **Group Policy Management Editor**.

    #### PowerShell

    1. Open **Terminal** as Administrator.
    1. Configure the policy settings.

        ````powershell
        $key = `
            'HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\KDC\Parameters'
        $gpo = Get-GPO -Name 'Custom Computer claims support kdc enable'
        $gpo | Set-GPRegistryValue `
            -Key $key -ValueName 'EnableCbacAndArmor' -Type DWord -Value 1
        $gpo | Set-GPRegistryValue `
            -Key $key -ValueName 'CbacAndArmorLevel' -Type DWord -Value 1
        ````

1. Update the group policy on the domain controller **VN1-SRV1**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

### Task 2: Enable claims support for clients

Perform this task on CL1.

1. Create the group policy object **Custom Computer claims support clients enable** and link it to the domain **ad.adatum.com**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. Enable Kerberos client support for claims, compound authentication, and Kerberos armoring in the group policy object.

    #### Group Policy Management Editor

    1. Open **Group Policy Management**.
    1. In Group Policy Management, expand Forest: **ad.adatum.com**, **Domains**, **ad.adatum.com**, and click **Group Policy Objects**.
    1. In the context menu of **Custom Computer claims support clients enable**, click **Edit**.
    1. In Group Policy Management Editor, under **Computer Configuration**, expand **Policies**, **Administrative Templates**, **System**, and click **Kerberos**.
    1. In the right pane, double-click **Kerberos client support for claims, compound authentication and Kerberos armoring**.
    1. In Kerberos client support for claims, compound authentication and Kerberos armoring, click **Enabled** and click **OK**.
    1. Close **Group Policy Management Editor**.

    #### PowerShell

    1. Open **Terminal** as Administrator.
    1. Configure the policy setting.

        ````powershell
        $key = `
            'HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\Kerberos\Parameters'
        Get-GPO -Name 'Custom Computer claims support clients enable' |
        Set-GPRegistryValue `
            -Key $key -ValueName 'EnableCbacAndArmor' -Type DWord -Value 1
        ````

## Exercise 2: Manage access based on user properties

1. [Create a new claim type](#task-1-create-a-new-claim-type) department for users
1. [Create a new share](#task-2-create-a-new-share) Research on VN1-SRV10 and grant users of the department Research modify permissions
1. [Verify access to the share](#task-3-verify-access-to-the-share) Research

    > Does a user of the department Research have access to the Research share?

    > Does a user of a department other than Research have access to the Research share?

### Task 1: Create a new claim type

Perform this task on CL1.

1. Create a claim type with the source attribute **department** and the suggested values **Finance**, **IT**, **Marketing**, and **Research**.

    [Creating a claim type](../General/Creating-a-claim-type.md)

### Task 2: Create a new share

Perform this task on CL1.

1. On **VN1-SRV10**, create the share **Research** for a new folder **D:\\Shares\\Research**. Enable access-based enumeration and encrypted data access. Use the following share permissions.

    | Account        | Permission   |
    |----------------|--------------|
    | Users          | Change       |
    | Administrators | Full Control |

    [Creating shares](../General/Creating-shares.md)

    *Note:* If you use PowerShell, add the parameters **-FolderEnumerationMode AccessBased** and **-EncryptData $true** to **New-SmbShare**. Create the folder first.

1. Open **Server Manager**.
1. In Server Manager, click **File and Storage Services**, **Shares**.
1. In Shares, in the context menu of **Research**, click **Properties**.
1. In Research Properties, click the page **Permissions**.
1. Under **Permissions**, click **Customize permissions...**.
1. In Advanced Security Settings for Research, on the tab **Permissions**, click **Disable inheritance**.
1. In the dialog **What would you like to do with the current inherited permissions?**, click **Convert inherited permissions into explicit permissions on this object.**
1. Under **Permission entries**, click the first entry with the **Principal** **Users (VN1-SRV10\\Users)** and click **Remove**. Repeat this step for all entries except for those with Principal **Administrators**, **SYSTEM**, and **CREATOR OWNER**.
1. Click **Add**.
1. In Permission Entry for Research, click **Select a principal**.
1. In Select User, Computer, Service Account, or Group, click **Locations...**
1. In Locations, click **VN1-SRV10.ad.adatum.com** and click **OK**.
1. In **Select User, Computer, Service Account, or Group**, in **Enter the object name to select**, type **Users** and click **OK**.
1. In **Permission entry for Research**, under **Basic permissions**, activate **Modify**.
1. Click **Add a condition**.
1. In the drop-downs, from left to right, click these entries ([figure 1]):

    * User
    * department
    * Equals
    * Value
    * Research

    ![Permission entry for Research with a user claim][figure 1]

    *Figure 1: Permission entry for Research with a user claim*

1. Click **OK**.
1. In **Advanced Security Settings for Research**, click **OK**.
1. In **Research Properties**, click **OK**.

### Task 3: Verify access to the share

Perform this task on CL2.

1. Open **Terminal**.
1. Invoke a group policy update.

    ````powershell
    gpupdate.exe
    ````

1. Sign out.
1. Sign in as **ad\Claire**.
1. Using **File Explorer**, navigate to \\\\VN1-SRV10\\Research.

    > Claire should have access to the share.

1. Create a file in the share.
1. Sign out.
1. Sign in as **ad\Milton**.
1. Using File Explorer, navigate to \\\\VN1-SRV10\\Research.

    > Milton should not be able to access the share.

1. Sign out.

## Exercise 3: Manage access based on device properties

1. [Modify claim type](#task-1-modify-claim-type) department to apply to computers as well as users and set the property department of CL2 to Research.
1. [Modify the share permissions](#task-2-modify-the-share-permissions) of Research so that only users from the department Research on computers from the department Research have Modify permissions
1. [Verify access to the share from authorized computer](#task-3-verify-access-to-the-share-from-authorized-computer)

    > Can a user from the department Research using a computer from the same department access the share?

1. [Verify access to the share from unauthorized computer](#task-4-verify-access-to-the-share-from-unauthorized-computer)

    > Can a user from the department Research using a computer from a different department access the share?

### Task 1: Modify claim type

#### Desktop experience

Perform this task on CL1.

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, click **Dynamic Access Control**.
1. In Dynamic Access Control, double-click **Claim Types**.
1. In Claim Types, double-click **department**.
1. In department, under **Claims of this type can be issued to the following classes**, activate the checkbox **Computer** and click **OK**.
1. In **Active Directory Administrative Center**, click **Global Search**.
1. In Global Search, in **Search**, type **CL2** and click **Search**.
1. Double-click the computer **CL2**.
1. In CL2, click the page **Extensions**.
1. Under Extensions, click the tab **Attribute Editor**.
1. On tab Attribute Editor, click **department** and click **Edit**.
1. In String Attribute Editor, under **Value**, type **Research** and click **OK**.
1. In **CL2**, click **OK**.
1. Restart **CL2**.

    [Restarting a server](../General/Restarting-a-server.md)

#### PowerShell

Perform this task on CL1.

1. Open **Terminal**.
1. Set the claim type **department** to apply to the classes **User** and **Computer**.

    ````powershell
    Get-ADClaimType -Identity department | 
    Set-ADClaimType -AppliesToClasses User, Computer
    ````

1. For the computer **CL2**, set the property **department** to **Research**.

    ````powershell
    Set-ADComputer -Identity CL2 -Add @{ department = 'Research' }
    ````

1. Restart **CL2**.

    [Restarting a server](../General/Restarting-a-server.md)

### Task 2: Modify the share permissions

Perform this task on CL1.

1. Open **Server Manager**.
1. In Server Manager, in the left pane, click **File and Storage Services**.
1. In File and Storage Services > Servers, on the left, click **Shares**.
1. In Server Manager > File and Storage Services > Shares, in the context-menu of **Research**, click **Properties**.
1. In Research Properties, click the page **Permissions**.
1. Under **Permissions**, click **Customize permissions...**.
1. Click **Users (VN1-SRV10\\Users)** and click **Edit**.
1. In Permission Entry for Research, in the row of the existing condition, click the drop-down **RESEARCH**, and click **Research** again.

    Note: Due to a bug in the user interface, you have to select the value again when modifying the permissions.

1. Click **Add a condition** and ensure, that in the drop-down between the two condition rows, **And** is selected.
1. For the new row, in the drop-downs, from left to right, click these entries ([figure 2]):

    * Device
    * department
    * Equals
    * Value
    * Research

    ![Permission entry for Research with a user claim and a device claim][figure 2]

    *Figure 2: Permission entry for Research with a user claim and a device claim*

1. Click **OK**.
1. In **Advanced Security Settings for Research**, click **OK**.
1. In **Research Properties**, click **OK**.

### Task 3: Verify access to the share from authorized computer

Perform this task on CL2.

1. Sign in as **ad\Claire**.
1. Using **File Explorer**, navigate to \\\\VN1-SRV10\\Research.

    > Claire should have access to the share.

1. Create a file in the share.
1. Sign out.

### Task 4: Verify access to the share from unauthorized computer

Perform this task on CL1.

1. Restart the computer.
1. Sign in as **ad\Claire**.
1. Using **File Explorer**, navigate to \\\\VN1-SRV10\\Research.

    > Claire should not have access to the share.

1. Sign out.

## Exercise 4: Manage access based on file resource properties

1. [Create a new claim type for users](#task-1-create-a-new-claim-type-for-users) based on the property title and  for Harry Lawrence and Elise Hughes, set the property title to Data Protection Manager
1. [Enable resource property](#task-2-enable-resource-property) Confidentiality
1. [Modify resource property](#task-3-modify-resource-property) Confidentiality on file Payroll.xlsx in the Finance share and Upcoming Campaign.pptx in the Marketing Share to High

    Note: In real world, you would not set the classification manually, but rather use the classification management feature of File Server Resource Management.

1. [Modify permissions](#task-4-modify-permissions) for the share Finance to allow access only for users with the job title Data Protection Manager.
1. [Verify access to a confidential file](#task-5-verify-access-to-a-confidential-file)

    > Is Harry able to open the file Payroll.xlsx?

    > Is Pia (another user in the Managers group) able to open the file Payroll.xlsx?

### Task 1: Create a new claim type for users

Perform this task on CL1.

1. Create a claim type with the source attribute **title**.

    [Creating a claim type](../General/Creating-a-claim-type.md)

1. For the users **Harry Lawrence** and **Elise Hughes**, set the property **Job title** to **Data Protection Manager**.

    #### Active Directory Administrative Center

    1. Open **Active Directory Administrative Center**.
    1. In Active Directory Administrative Center, click **ad (local)**.
    1. In ad (local), double-click **Managers**.
    1. In Managers, double-click **Harry Lawrence**.
    1. In Harry Lawrence, under **Organization**, in **Job title**, type **Data Protection Manager** and click **OK**.
    1. In **Active Directory Administrative Center**, click **ad (local)**.
    1. In ad (local), double-click **Marketing**.
    1. In Marketing, double-click **Elise Hughes**.
    1. In Elise Hughes, under **Organization**, in **Job title**, type **Data Protection Manager** and click **OK**.

    #### PowerShell

    1. Open **Terminal**.
    1. Set the title of the users.

        ````powershell
        'Harry', 'Elise' | ForEach-Object {
            Set-ADUser -Identity $PSItem -Title 'Data Protection Manager'
        }
        ````

### Task 2: Enable resource property

Perform this task on CL1.

1. Enable the resource property **Confidentiality** (```Confidentiality_MS```).

    [Enabling a resource property](../General/Enabling-a-resource-property.md)

### Task 3: Modify resource property

Perform this task on VN1-SRV10.

1. In **File Explorer**, navigate to **D:\\Shares\\Finance**.
1. In Finance, in the context-menu of **Payroll.xlsx**, click **Properties**.
1. In Payroll.xlsx Properties, click the tab **Classification**.
1. On tab Classification, click **Confidentiality**, and, under **Value**, click **High**. Click **OK**.

Repeat the task for the file **D:\\Shares\\Marketing\\Upcoming Campaign.pptx**.

### Task 4: Modify permissions

Perform this task on CL1.

1. Open **Server Manager**.
1. In Server Manager, in the left pane, click **File and Storage Services**.
1. In File and Storage Services > Servers, on the left, click **Shares**.
1. In Server Manager > File and Storage Services > Shares, in the context-menu of **Finance**, click **Properties**.
1. In Research Properties, click the page **Permissions**.
1. Under **Permissions**, click **Customize permissions...**.
1. Click **Finance Modify (AD\\Finance Modify)** and click **Edit**.
1. In Permission Entry for Finance, click **Add a condition**.
1. For the new row, in the drop-downs, from left to right, click these entries:

    * Resource
    * Confidentiality
    * Greater than
    * Value
    * Moderate

1. Click **Add a condition** and ensure that, in the drop-down between the rows, **And** is selected.
1. For the new row, in the drop-downs, from left to right, click or type these entries:

    * User
    * title
    * Equals
    * Value
    * Data Protection Manager

1. Click **Add a condition** and, in the drop-down between the rows, select **Or**.
1. For the new row, in the drop-downs, from left to right, click these entries:

    * Resource
    * Confidentiality
    * Less than or equal to
    * Value
    * Moderate

1. Click **Add a condition** and, in the drop-down between the rows, select **Or**.
1. For the new row, in the drop-downs, from left to right, click these entries:

    * Resource
    * Confidentiality
    * Not exists

    Now, the permission entry should look like in [figure 3].

    ![Permission entry for Finance with conditions][figure 3]

    *Figure 3: Permission entry for Finance with conditions*

1. Click **OK**.

    You may repeat from step 7 for the entry **Finance Modify (AD\\Finance Modify)**, but it is not necessary for this lab.

1. In **Advanced Security Settings for Finance**, click **OK**.
1. In **Finance Properties**, click **OK**.

### Task 5: Verify access to a confidential file

Perform this task on CL2.

1. Sign in as **ad\Harry**.
1. Using **File Explorer**, navigate to **\\\\VN1-SRV10\\Finance**.
1. Open the file **Payroll**.

    > Harry should be able to open the file.

1. Open any other file in the share.

    > Harry should be able to open any file.

1. Sign out.
1. Sign in as **ad\Pia**.
1. Using **File Explorer**, navigate to **\\\\VN1-SRV10\\Finance**.

    > Pia does not see the file Payroll.

1. Open any other file in the share.

    > Pia should be able to open any other file.

1. Sign out.

## Exercise 5: Manage access using a central access policy

1. [Create a Central Access Policy](#task-1-create-a-central-access-policy) with a Central Access Rule granting modify permissions to users with the title Data Protection Manager on files with the property Confidentiality set to High or greater
1. [Apply Central Access Policy](#task-2-apply-central-access-policy) to all computer in the domain
1. [Use Central Access Policy](#task-3-use-central-access-policy) on the Marketing share
1. [Verify access to confidential file](#task-4-verify-access-to-confidential-file) Upcoming Campaign in the Marketing share with the users Elise and Teddy

    > Does Elise have access to the file?

    > Does Teddy have access to the file?

### Task 1: Create a Central Access Policy

Perform this task on CL1.

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, cick **Dynamic Access Control**.
1. In Dynamic Access Control, double-click **Central Access Rules**.
1. In Central Access Rules, in the **Tasks** pane, click **New**, **Central Access Rule**.
1. In Create Central Access Rule, under **General**, in **Name**, type **Allow Modify on Confidentiality High for DPM**.
1. Under **Target Resources**, click **Edit...**
1. In Central Access Rule, click **Add a condition**.
1. For the new row, in the drop-downs, from left to right, click these entries:

    * Resource
    * Confidentiality
    * Greater than or equal to
    * Value
    * High

1. Under **Permissions**, click **Use following permissions as current permissions** and click **Edit...**
1. In Advanced Security Settings for Permissions, click **Add**.
1. In Permission Entry for Research, click **Select a principal**.
1. In **Select User, Computer, Service Account, or Group**, in **Enter the object name to select**, type **Authenticated Users** and click **OK**.
1. In **Advanced Security Settings for Permissions**, under **Basic permissions**, activate **Modify**.
1. Click **Add a condition**.
1. In the drop-downs, from left to right, click these entries:

    * User
    * title
    * Equals
    * Value
    * Data Protection Manager

1. Click **OK**.

    > In **Advanced Security Settings for Permissions**, the entries should be equal to the table below.

    | Type  | Principal                            | Type  | Access       | Condition                                     | Inherited from |
    |-------|--------------------------------------|-------|--------------|-----------------------------------------------|----------------|
    | Allow | OWNER RIGHTS                         | Allow | Full Control |                                               | None           |
    | Allow | Administrators (CL1\\Administrators) | Allow | Full Control |                                               | None           |
    | Allow | SYSTEM                               | Allow | Full Control |                                               | None           |
    | Allow | Authenticated Users                  | Allow | Modify       | (User.title Equals "Data Protection Manager") | None           |

1. Click **OK**.
1. In **Create Central Access Rule: Allow Modify on Confidentiality High for DPM**, click **OK**.
1. In **Active Directory Administrative Center**, click **Dynamic Access Control**.
1. In Dynamic Access Control, double-click **Central Access Policies**.
1. In Central Access Policies, in the **Tasks** pane, click **New**, **Central Access Policy**.
1. In Create Central Access Policy, under **General**, in **Name**, type **GDPR Policy**.
1. Under Member Central Access Rules, cick **Add...**
1. In Add Central Access Rules, click **Allow Modify on Confidentiality High for DPM**, click **\>\>**, and click **OK**.
1. In **Create Central Access Policy: GDPR Policy**, click **OK**.

### Task 2: Apply Central Access Policy

Perform this task on CL1.

1. Create the group policy object **Custom Computer Central Access Policies** and link it to the domain **ad.adatum.com**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: ad.adatum.com**, **Domains**, **ad.adatum.com**, and click **Group Policy Objects**.
1. In the context menu of **Custom Computer Central Access Policies**, click **Edit**.
1. In Group Policy Management Editor, expand **Computer Configuration**, **Policies**, **Windows Settings**, **Security Settings**, **File System**, and click **Central Access Policy**.
1. In the context menu of **Central Access Policy**, click **Manage Central Access Policies...**
1. In Central Access Policies Configuration, click **GDPR Policy**, click **Add \>**, and click **OK**.
1. Close **Group Policy Management Editor**.
1. Update the group policy on **VN1-SRV10**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

### Task 3: Use Central Access Policy

Perform this task on CL1.

1. Open **Server Manager**.
1. In Server Manager, in the left pane, click **File and Storage Services**.
1. In File and Storage Services > Servers, on the left, click **Shares**.
1. In Server Manager > File and Storage Services > Shares, in the context-menu of **Marketing**, click **Properties**.
1. In Research Properties, click the page **Permissions**.
1. In Advanced Security Settings for Marketing, click the tab **Central Policy**.

    If you do not see the tab **Central Policy**, wait for a few minutes, or follow these steps:

    1. Restart **VN1-SRV10**.

        [Restarting a server](../General/Restarting-a-server.md)

1. On tab Central Policy, beside **Central Policy**, click **Change**. In the drop-down, click **GDPR Policy**. Beside **Applies to**, click **Files only**. Click **OK**.
1. In **Marketing Properties**, click **OK**.

    A red banner **Expression evaluated to false** appears on top of the dialog.

1. Click **Cancel**.

### Task 4: Verify access to confidential file

Perform this task on CL2.

1. Sign in as **ad\Elise**.
1. Using **File Explorer**, navigate to **\\\\VN1-SRV10\\Marketing**.
1. Open the file **Upcoming Campaign**.

    > Elise should be able to open the file.

1. Open any other file in the share.

    > Elise should be able to open any file.

1. Sign out.
1. Sign in as **ad\Teddy**.
1. Using **File Explorer**, navigate to **\\\\VN1-SRV10\\Marketing**.

    > Teddy does not see the file Upcoming Campaign.

1. Open any other file in the share.

    > Teddy should be able to open any other file.

1. Sign out.

[figure 1]: ../../images/Permission-entry-for-research.png
[figure 2]: ../../images/Permission-entry-for-research-with-device-claim.png
[figure 3]: ../../images/Permission-entry-for-finance.png