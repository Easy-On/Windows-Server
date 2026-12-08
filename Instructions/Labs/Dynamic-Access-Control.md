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

1. On **CL1**, create the group policy object **Custom Computer claims support kdc enable** and link it to the organizational unit **Domain Controllers**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. On **CL1**, in the group policy object **Custom Computer claims support kdc enable**, enable KDC support for claims, compound authentication, and Kerberos armoring with the option **Supported**.

    [Enabling KDC support for claims using a group policy object](../General/Enabling-KDC-support-for-claims-using-a-group-policy-object.md)

1. On **CL1**, update the group policy on the domain controller **VN1-SRV1**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

1. On **CL1**, create the group policy object **Custom Computer claims support clients enable** and link it to the domain **ad.adatum.com**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. On **CL1**, in the group policy object **Custom Computer claims support clients enable**, enable Kerberos client support for claims, compound authentication, and Kerberos armoring.

    [Enabling Kerberos client support for claims using a group policy object](../General/Enabling-Kerberos-client-support-for-claims-using-a-group-policy-object.md)

## Exercise 2: Manage access based on user properties

1. On **CL1**, create a claim type with the source attribute **department** and the suggested values **Finance**, **IT**, **Marketing**, and **Research**.

    [Creating a claim type](../General/Creating-a-claim-type.md)

1. On **CL1**, create the share **Research** for a new folder **D:\\Shares\\Research** on **VN1-SRV10**. Enable access-based enumeration and encrypted data access. Use the share permissions **Change** for **Users** and **Full Control** for **Administrators**.

    [Creating folders](../General/Creating-folders.md)

    [Creating shares](../General/Creating-shares.md)

    *Note:* If you use PowerShell, use the parameters **-FolderEnumerationMode AccessBased** and **-EncryptData $true** of **New-SmbShare**.

1. On **CL1**, on the folder **Research**, remove all permission entries except for **Administrators**, **SYSTEM**, and **CREATOR OWNER** and grant **Users** (local group of **VN1-SRV10**) the permission **Modify** with the condition **User.department Equals Research**.

    [Configuring a conditional access entry on a folder](../General/Configuring-a-conditional-access-entry-on-a-folder.md)

    The condition looks like in [figure 1].

    ![Permission entry for Research with a user claim][figure 1]

    *Figure 1: Permission entry for Research with a user claim*

1. On **CL2**, update the group policy, sign out, and sign in as **ad\\Claire**. Navigate to **\\\\VN1-SRV10\\Research** and create a file. Then, sign out and sign in as **ad\\Milton** and navigate to **\\\\VN1-SRV10\\Research**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

    > Does a user of the department Research have access to the Research share? Claire should have access to the share.

    > Does a user of a department other than Research have access to the Research share? Milton should not be able to access the share.

## Exercise 3: Manage access based on device properties

1. On **CL1**, set the claim type **department** to apply to the classes **User** and **Computer**.

    [Setting the classes of a claim type](../General/Setting-the-classes-of-a-claim-type.md)

1. On **CL1**, set the attribute **department** of the computer **CL2** to **Research**.

    [Setting attributes of Active Directory objects](../General/Setting-attributes-of-Active-Directory-objects.md)

1. On **CL1**, restart **CL2**.

    [Restarting a server](../General/Restarting-a-server.md)

1. On **CL1**, change the permission entry of **Users** on the folder **Research** so that it requires both **User.department Equals Research** and **Device.department Equals Research**.

    [Configuring a conditional access entry on a folder](../General/Configuring-a-conditional-access-entry-on-a-folder.md)

    The conditions look like in [figure 2].

    ![Permission entry for Research with a user claim and a device claim][figure 2]

    *Figure 2: Permission entry for Research with a user claim and a device claim*

1. On **CL2**, sign in as **ad\\Claire**, navigate to **\\\\VN1-SRV10\\Research**, create a file, and sign out.

    > Can a user from the department Research using a computer from the same department access the share? Claire should have access to the share.

1. On **CL1**, restart the computer, sign in as **ad\\Claire**, and navigate to **\\\\VN1-SRV10\\Research**. Then sign out.

    [Restarting a server](../General/Restarting-a-server.md)

    > Can a user from the department Research using a computer from a different department access the share? Claire should not have access to the share.

## Exercise 4: Manage access based on file resource properties

1. On **CL1**, create a claim type with the source attribute **title**.

    [Creating a claim type](../General/Creating-a-claim-type.md)

1. On **CL1**, set the job title of the users **Harry Lawrence** (Managers) and **Elise Hughes** (Marketing) to **Data Protection Manager**.

    [Setting attributes of Active Directory objects](../General/Setting-attributes-of-Active-Directory-objects.md)

1. On **CL1**, enable the resource property **Confidentiality** (```Confidentiality_MS```).

    [Enabling a resource property](../General/Enabling-a-resource-property.md)

1. On **VN1-SRV10**, set the property **Confidentiality** of the file **D:\\Shares\\Finance\\Payroll.xlsx** and of the file **D:\\Shares\\Marketing\\Upcoming Campaign.pptx** to **High**.

    [Setting the classification property of a file](../General/Setting-the-classification-property-of-a-file.md)

1. On **CL1**, change the permission entry **Finance Modify (AD\\Finance Modify)** on the share **Finance** so that it requires the following conditions.

    * **Resource.Confidentiality Greater than Moderate** and **User.title Equals Data Protection Manager**
    * or **Resource.Confidentiality Less than or equal to Moderate**
    * or **Resource.Confidentiality Not exists**

    [Configuring a conditional access entry on a folder](../General/Configuring-a-conditional-access-entry-on-a-folder.md)

    The permission entry looks like in [figure 3]. You may repeat this step for the entry **Finance Read (AD\\Finance Read)**, but it is not necessary for this lab.

    ![Permission entry for Finance with conditions][figure 3]

    *Figure 3: Permission entry for Finance with conditions*

1. On **CL2**, sign in as **ad\\Harry**, navigate to **\\\\VN1-SRV10\\Finance**, open the file **Payroll** and any other file, and sign out. Then, sign in as **ad\\Pia**, navigate to **\\\\VN1-SRV10\\Finance**, and open any file.

    > Is Harry able to open the file Payroll.xlsx? Harry should be able to open any file.

    > Is Pia (another user in the Managers group) able to open the file Payroll.xlsx? Pia does not see the file Payroll but should be able to open any other file.

## Exercise 5: Manage access using a central access policy

1. On **CL1**, create the central access rule **Allow Modify on Confidentiality High for DPM**. The target resources are files with **Resource.Confidentiality Greater than or equal to High**. **Authenticated Users** get the permission **Modify** with the condition **User.title Equals Data Protection Manager**.

    [Creating a central access rule](../General/Creating-a-central-access-rule.md)

1. On **CL1**, create the central access policy **GDPR Policy** with the member rule **Allow Modify on Confidentiality High for DPM**.

    [Creating a central access policy](../General/Creating-a-central-access-policy.md)

1. On **CL1**, create the group policy object **Custom Computer Central Access Policies** and link it to the domain **ad.adatum.com**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. On **CL1**, in the group policy object **Custom Computer Central Access Policies**, publish the central access policy **GDPR Policy**.

    [Publishing central access policies using a group policy object](../General/Publishing-central-access-policies-using-a-group-policy-object.md)

1. On **CL1**, update the group policy on **VN1-SRV10**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

1. On **CL1**, apply the central access policy **GDPR Policy** to the share **Marketing** on **VN1-SRV10** and apply it to **Files only**.

    [Applying a central access policy to a share](../General/Applying-a-central-access-policy-to-a-share.md)

1. On **CL2**, sign in as **ad\\Elise**, navigate to **\\\\VN1-SRV10\\Marketing**, open the file **Upcoming Campaign** and any other file, and sign out. Then, sign in as **ad\\Teddy**, navigate to **\\\\VN1-SRV10\\Marketing**, and open any file.

    > Does Elise have access to the file? Elise should be able to open any file.

    > Does Teddy have access to the file? Teddy does not see the file Upcoming Campaign but should be able to open any other file.

[figure 1]: ../../images/Permission-entry-for-research.png
[figure 2]: ../../images/Permission-entry-for-research-with-device-claim.png
[figure 3]: ../../images/Permission-entry-for-finance.png
