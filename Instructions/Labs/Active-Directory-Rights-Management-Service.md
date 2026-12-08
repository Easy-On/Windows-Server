# Lab: Active Directory Rights Management Service

## Required VMs

* VN1-SRV1
* VN1-SRV3
* VN1-SRV4
* VN1-SRV6
* VN2-SRV1
* VN2-SRV2
* CL1

## Setup

1. On **CL1**, sign in as **ad\\Administrator**.

1. Run **Terminal** as Administrator.

1. Execute the following commands:

    ````powershell
    C:\LabResources\Solutions\Set-CertTemplatePermissions.ps1 `
        -Template WebServer `
        -ComputerName 'VN2-SRV1', 'VN2-SRV2' `
        -Verbose
    
    Get-ADUser -Filter * | ForEach-Object { 
        $PSItem | 
        Set-ADUser -EmailAddress "$($PSItem.SamAccountName)@adatum.com" 
    }

    Get-ADGroup -Filter * | ForEach-Object { 
        $PSItem | Set-ADGroup -Replace @{ mail="$($PSItem.Name)@adatum.com" } 
    }
    ````

1. On **VN1-SRV1**, sign in as **ad\\Administrator**.

## Introduction

To prevent leaks of confidential documents from your organization, you configure an Active Directory Rights Management Cluster and verify its operation.

## Exercises

1. [Create an Active Directory Rights Management Cluster](#exercise-1-create-an-active-directory-rights-management-cluster)
1. [Configure the Active Directory Rights Management Cluster](#exercise-2-configure-active-directory-rights-management)
1. [Validate Active Directory Rights Management](#exercise-3-validate-active-directory-rights-management)

## Exercise 1: Create an Active Directory Rights Management Cluster

1. On **CL1**, in the domain **ad.adatum.com**, create the organizational unit **Service Accounts**.

    [Creating organizational units](../General/Creating-organizational-units.md)

1. On **CL1**, in the organizational unit **Service Accounts**, create the service account **Active Directory Rights Management Service Account** with the logon name **SvcRMS** (**SvcRMS@ad.adatum.com**) and a secure password that never expires.

    [Creating a service account](../General/Creating-a-service-account.md)

1. On **CL1**, on **VN1-SRV1**, in the zone **ad.adatum.com**, create the following host records.

    | Name  | IP address |
    |-------|------------|
    | rms   | 10.1.2.8   |
    | rms   | 10.1.2.16  |
    | rmsdb | 10.1.1.24  |

    [Creating DNS host records](../General/Creating-DNS-host-records.md)

1. On **CL1**, create the group policy object **Custom User Internet Settings** and link it to the domain **ad.adatum.com**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. On **CL1**, in the group policy object **Custom User Internet Settings**, assign **https://\\*.ad.adatum.com** to the Intranet zone (zone **1**) using the policy setting **Site to Zone Assignment List**.

    [Assigning sites to Internet Explorer security zones using a group policy object](../General/Assigning-sites-to-Internet-Explorer-security-zones-using-a-group-policy-object.md)

1. On **CL1**, install the role service **Active Directory Rights Management Server** (```ADRMS-Server```) and the **Web Server Management Console** (```Web-Mgmt-Console```) with the management tools on **VN2-SRV1** and **VN2-SRV2**.

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

1. On **VN2-SRV1**, request a web server certificate with the common name **rms.ad.adatum.com** and the DNS names **rms.ad.adatum.com**, **rms**, **VN2-SRV1.ad.adatum.com**, and **VN2-SRV1**.

    [Requesting a web server certificate](../General/Requesting-a-web-server-certificate.md)

1. On **VN2-SRV1**, create the AD RMS cluster using **rmsdb.ad.adatum.com** as database server (default instance), the service account **SvcRMS@ad.adatum.com**, the cluster URL **https://rms.ad.adatum.com**, the web server certificate for **rms.ad.adatum.com**, and the licensor certificate name **Adatum-RMS-Server-Licensor-Certificate**. Use cryptographic mode 2 and centrally managed key storage. Take a note of the cluster key password.

    [Creating an AD RMS cluster](../General/Creating-an-AD-RMS-cluster.md)

1. On **VN2-SRV2**, request a web server certificate with the common name **rms.ad.adatum.com** and the DNS names **rms.ad.adatum.com**, **rms**, **VN2-SRV2.ad.adatum.com**, and **VN2-SRV2**.

    [Requesting a web server certificate](../General/Requesting-a-web-server-certificate.md)

1. On **CL1**, expand the cluster to **VN2-SRV2**. Use the database server **rmsdb.ad.adatum.com**, the default instance, the configuration database (**DRMS_Config_rms_ad_adatum_com_80** in the wizard, **DRMS_Config_rms_ad_adatum_com_443** in PowerShell), the service account **SvcRMS@ad.adatum.com**, and the cluster key password you noted before.

    [Joining an AD RMS cluster](../General/Joining-an-AD-RMS-cluster.md)

## Exercise 2: Configure Active Directory Rights Management

1. On **VN2-SRV1**, sign out and sign in as **ad\\Administrator**. Configure the extranet URLs for licensing and certification to use the FQDN **rms.adatum.com**.

    [Configuring extranet URLs for AD RMS](../General/Configuring-extranet-URLs-for-AD-RMS.md)

1. On **VN2-SRV1**, back up the Server Licensor Certificate **Adatum-RMS-Server-Licensor-Certificate** by exporting the trusted publishing domain to **\\\\VN1-SRV6\\IT\\Adatum-RMS-Server-Licensor-Certificate**.

    [Exporting the AD RMS trusted publishing domain](../General/Exporting-the-AD-RMS-trusted-publishing-domain.md)

1. On **VN2-SRV1**, create a rights policy template for the language **English (United States)** with the name **Research** and the description **Grants access to members of Research**. Grant **research@adatum.com** the rights **Edit**, **Reply**, and **Reply All**. The use license expires after 7 days.

    [Creating an AD RMS rights policy template](../General/Creating-an-AD-RMS-rights-policy-template.md)

## Exercise 3: Validate Active Directory Rights Management

1. On **CL2**, sign in as **ad\\Ilga**, create a document with the content **=lorem()**, restrict access with the template **Research**, and save it as **C:\\Users\\Public\\Documents\\Research results**. Sign out.

    [Protecting a Word document with restricted access](../General/Protecting-a-Word-document-with-restricted-access.md)

1. On **CL2**, sign in as **ad\\Max**, open **C:\\Users\\Public\\Documents\\Research results**, change the document and save it. Sign out.

    > Can Max open the document? The document should be displayed.

    > Can Max copy content from the document to the clipboard? The clipboard commands should be disabled.

    > Can Max print the document? **File**, **Print** should be disabled. You should be able to change the document.

1. On **CL2**, sign in as **ad\\Lara**, try to open **C:\\Users\\Public\\Documents\\Research results**, and copy it to **Documents**. Sign out. Then sign in as **ad\\Administrator** and try to open the document. Sign out.

    [Copying files and folders](../General/Copying-files-and-folders.md)

    > Can the Lara or Administrator open the document? You should not be able to open the document.

    > Can the Lara copy the file? You should still be able to copy the file.

1. On **VN2-SRV1**, enable super users and configure the group **IT** (**IT@adatum.com**) as super user group.

    [Configuring AD RMS super users](../General/Configuring-AD-RMS-super-users.md)

1. On **CL2**, sign in as **ad\\Lara**, who is a member of the group IT, open **Research results**, and try to remove the restrictions (**File**, **Info**, **Protect Document**, **Restrict Access**, **Unrestricted Access**). Cancel the operation by clicking **No** in the message box Are you sure you want to remove permission? Sign out. If time permits, verify that **ad\\Administrator** still does not have access to the document.

    > Can Lara remove the restrictions? You should not be able to open the document, but you are asked whether to remove the permissions.

1. On **VN2-SRV1**, disable super users.

    [Configuring AD RMS super users](../General/Configuring-AD-RMS-super-users.md)

