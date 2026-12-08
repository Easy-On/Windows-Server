# Lab: Distributed File System and Azure File Sync

## Required VMs

* VN1-SRV1
* VN1-SRV4
* VN1-SRV6
* VN1-SRV10
* VN2-SRV1
* CL1
* CL2

## Setup

1. On **CL1**, sign in as **ad\Administrator**.
1. On **CL2**, sign in as **.\Administrator**.

You need sign-in credentials for an active Azure Subscription in which you have the permissions to create resources. Moreover, you need to have the Global Administrator role in Azure Active Directory. Ask your instructor for help, if you are unsure.

## Introduction

Adatum wants unify the namespace of file servers using Distributed File System. Moreover, Adatum wants to increase performance of file access in VNet2. Adatum wants to evaluate DFS-R and Azure File Sync to replicate the file shares to a server in VNet2.

## Exercises

1. [Configuring and validating a DFS namespace](#exercise-1-configuring-and-validating-a-dfs-namespace)
1. [Replicating files with DFS-R and adding DFS targets](#exercise-2-replicating-files-with-dfs-r-and-adding-dfs-targets)
1. [Replicating files with Azure File Sync](#exercise-3-replicating-files-with-azure-file-sync)

## Exercise 1: Configuring and validating a DFS namespace

1. [Install the DFS Namespaces role service](#task-1-install-the-dfs-namespaces-role-service) on VN1-SRV6
1. [Create a domain-based namespace](#task-2-create-a-domain-based-namespace) with the name Company Data on VN1-SRV6
1. [Create DFS folders](#task-3-create-dfs-folders) in the namespace Company Data: Departments and, under Departments, Finance, IT, and Marketing, targeting the respective shares on VN1-SRV10
1. [Validate DFS](#task-4-validate-dfs)

    > What is the actual location of \\\\ad.adatum.com\\Company Data\\Departments?

    > What is the actual location of \\\\ad.adatum.com\\Company Data\\IT?

    > What is the content of \\\\ad.adatum.com\\Company Data\\IT?

### Task 1: Install the DFS Namespaces role service

Perform this task on CL1.

1. On **VN1-SRV6**, install the role service **DFS Namespaces** (```FS-DFS-Namespace```).

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

### Task 2: Create a domain-based namespace

Perform this task on CL1.

1. Create a domain-based namespace with the name **Company Data** in the domain **ad.adatum.com** on the namespace server **VN1-SRV6**, using Windows Server 2008 mode.

    [Creating a domain-based DFS namespace](../General/Creating-a-domain-based-DFS-namespace.md)

### Task 3: Create DFS folders

Perform this task on CL1.

1. In the namespace **\\\\ad.adatum.com\\Company Data**, create the folder **Departments** without a folder target.

    [Creating DFS folders](../General/Creating-DFS-folders.md)

1. In the folder **Departments**, create the folders **Finance**, **IT**, and **Marketing**, with the following folder targets.

    | Folder    | Folder target            |
    |-----------|--------------------------|
    | Finance   | \\\\VN1-SRV10\\Finance   |
    | IT        | \\\\VN1-SRV10\\IT        |
    | Marketing | \\\\VN1-SRV10\\Marketing |

    [Creating DFS folders](../General/Creating-DFS-folders.md)

### Task 4: Validate DFS

Perform this task on CL1.

1. In **File Explorer**, navigate to **\\\\ad.adatum.com\\Company Data**. You will have to type the full path in the address bar.
1. In \\\\ad.adatum.com\\Company Data, in the context-menu of **Departments**, click **Properties**.
1. In Departments Properties, click the tab **DFS**.

    > You should see the actual locaiton of the Departments folder, which is \\\\vn1-srv6.ad.adatum.com\\Company Data.

1. Click **Cancel**.
1. In **File Explorer**, in \\\\ad.adatum.com\\Company Data, double-click **Departments**.
1. In \\\\ad.adatum.com\\Company Data\\Departments, in the context-menu of **IT**, click **Properties**.
1. In IT Properties, click the tab **DFS**.

    > You see the actual location of the IT folder, which is \\\\vn1-srv10\\IT.

1. Click **Cancel**.
1. In **File Explorer**, in \\\\ad.adatum.com\\Company Data\\Departments, double-click **IT**.

    > The content of the folder IT should be the same as in the share on \\\\vn1-srv10\\IT.

## Exercise 2: Replicating files with DFS-R and adding DFS targets

1. [Create an Active Directory site topology](#task-1-create-an-active-directory-site-topology) for VNet1, VNet2, and VNet3
1. [Install the DFS Namespaces role service on additional server](#task-2-install-the-dfs-namespaces-role-service-on-additional-server) VN2-SRV1
1. [Install the DFS Replication role service](#task-3-install-the-dfs-replication-role-service) on VN1-SRV10 and VN2-SRV1
1. [Add a namespace server](#task-4-add-namespace-server) VN2-SRV1 to the Company Data namespace
1. [Replicate files](#task-5-replicate-files) in shares Finance, IT, and Marketing between VN1-SRV10 and VN2-SRV1
1. [Create additional DFS targets](#task-6-create-additional-dfs-targets) for Finance, IT, and Marketing targeting VN2-SRV1
1. [Validate DFS-R and DFS targets](#task-7-validate-dfs-r-and-dfs-targets) on CL2

    > What is the active path of \\\\ad.adatum.com\\Company Data?

    > What is the active path of \\\\ad.adatum.com\\Company Data\\Departments\\IT?

    > What is the content of \\\\ad.adatum.com\\Departments\\IT?

1. [Delete replication group](#task-8-delete-replication-group)

### Task 1: Create an Active Directory site topology

Perform this task on CL1.

1. Rename the site **Default-First-Site-Name** to **VNet1** and create the sites **VNet2** and **VNet3** in the site link **DEFAULTIPSITELINK**. Create the subnets according to the following table.

    | Subnet      | Site  |
    |-------------|-------|
    | 10.1.1.0/24 | VNet1 |
    | 10.1.2.0/24 | VNet2 |
    | 10.1.3.0/24 | VNet3 |

    [Creating Active Directory sites and subnets](../General/Creating-Active-Directory-sites-and-subnets.md)

1. Restart **VN1-SRV6**, **VN1-SRV10**, **VN2-SRV1**, **CL2**, and then **CL1**, so that the computers recognize their new sites.

    [Restarting a server](../General/Restarting-a-server.md)

1. After the restart of CL1, sign in as **ad\\Administrator**.

### Task 2: Install the DFS Namespaces role service on additional server

Perform this task on CL1.

1. On **VN2-SRV1**, install the role service **DFS Namespaces** (```FS-DFS-Namespace```).

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

### Task 3: Install the DFS Replication role service

Perform this task on CL1.

1. On **VN1-SRV10** and **VN2-SRV1**, install the role service **DFS Replication** (```FS-DFS-Replication```).

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

### Task 4: Add namespace server

Perform this task on CL1.

1. Add **VN2-SRV1** as namespace server to the namespace **\\\\ad.adatum.com\\Company Data**.

    [Adding a namespace server](../General/Adding-a-namespace-server.md)

    > You should see two namespace servers \\\\VN1-SRV6.ad.adatum.com\\Company Data and \\\\VN2-SRV1.ad.adatum.com\\Company Data.

### Task 5: Replicate files

Perform this task on CL1.

1. On **VN2-SRV1**, create the folders **C:\\Shares\\Finance**, **C:\\Shares\\IT**, and **C:\\Shares\\Marketing**.

    ````powershell
    Invoke-Command -ComputerName VN2-SRV1 -ScriptBlock {
        'Finance', 'IT', 'Marketing' | ForEach-Object {
            New-Item -Path "C:\Shares\$PSItem" -ItemType Directory -Force
        }
    }
    ````

1. Create a replication group with the following settings.

    | Setting                | Value                          |
    |------------------------|--------------------------------|
    | Replication group type | Multipurpose replication group |
    | Name                   | **Department folders**         |
    | Members                | **VN1-SRV10**, **VN2-SRV1**    |
    | Topology               | Full mesh                      |
    | Schedule and bandwidth | Replicate continuously, Full   |
    | Primary member         | **VN1-SRV10**                  |

    | Replicated folder | Path on VN1-SRV10     | Path on VN2-SRV1      |
    |-------------------|-----------------------|-----------------------|
    | Finance           | D:\\Shares\\Finance   | C:\\Shares\\Finance   |
    | IT                | D:\\Shares\\IT        | C:\\Shares\\IT        |
    | Marketing         | D:\\Shares\\Marketing | C:\\Shares\\Marketing |

    [Creating a DFS replication group](../General/Creating-a-DFS-replication-group.md)

1. In **File Explorer**, navigate to **\\\\VN2-SRV1\\C$\\Shares\\Finance**.

    After a few moments, you should see the same files as in \\\\VN1-SRV10\\Finance.

You may repeat the last step for the folders **IT** and **Marketing**.

### Task 6: Create additional DFS targets

Perform this task on CL1.

1. On **VN2-SRV1**, create the shares **Finance**, **IT**, and **Marketing** for the folders **C:\\Shares\\Finance**, **C:\\Shares\\IT**, and **C:\\Shares\\Marketing**. Use the following share permissions.

    | Account               | Permission   |
    |-----------------------|--------------|
    | Administrators        | Full Control |
    | \<Share name\> Modify | Change       |
    | \<Share name\> Read   | Read         |

    Remove the permission for **Everyone**.

    [Creating shares](../General/Creating-shares.md)

1. In the folders **Finance**, **IT**, and **Marketing** in the folder **Departments**, add the folder targets **\\\\VN2-SRV1\\Finance**, **\\\\VN2-SRV1\\IT**, and **\\\\VN2-SRV1\\Marketing**. Do not create a replication group, as you created it in the previous task.

    [Adding a DFS folder target](../General/Adding-a-DFS-folder-target.md)

### Task 7: Validate DFS-R and DFS targets

Perform this task on CL2.

1. Sign in as **ad\\Administrator**
1. In **File Explorer**, navigate to **\\\\ad.adatum.com\\Company Data**. You will have to type the full path in the address bar.
1. In \\\\ad.adatum.com\\Company Data, in the context-menu of **Departments**, click **Properties**.
1. In Departments Properties, click the tab **DFS**.

    > The active path should be \\\\VN2-SRV1.ad.adatum.com\\Company Data.

1. Click **Cancel**.
1. In **File Explorer**, in \\\\ad.adatum.com\\Company Data, double-click **Departments**.
1. In \\\\ad.adatum.com\\Company Data\\Departments, in the context-menu of **IT**, click **Properties**.
1. In IT Properties, click the tab **DFS**.

    > The active path should be \\\\VN2-SRV1.ad.adatum.com\\Company Data\\Departments\\IT.

1. Click **Cancel**.
1. In **File Explorer**, in \\\\ad.adatum.com\\Company Data\\Departments, double-click **IT**.

    > The content of the folder IT should be the same as in the share on \\\\VN1-SRV10\\IT.

If time permits, you may also check the Finance and the Marketing folders.

### Task 8: Delete replication group

Perform this task on CL1.

1. Remove the replication group **Department folders**.

    [Removing a DFS replication group](../General/Removing-a-DFS-replication-group.md)

## Exercise 3: Replicating files with Azure File Sync

1. [Remove existing content in shares](#task-1-remove-existing-content-in-shares) on VN2-SRV1
1. [Create a Storage Sync Service and register server using Windows Admin Center](#task-2-create-a-storage-sync-service-and-register-server-using-windows-admin-center) VN1-SRV10
1. [Download Azure File Sync agent](#task-3-download-azure-file-sync-agent)
1. [Register an additional server](#task-4-register-an-additional-server) VN2-SRV1
1. [Sync folder](#task-5-sync-folder) Finance on VN1-SRV10
1. [Add server endpoint](#task-6-add-server-endpoint) VN2-SRV1
1. [Validate DFS with Azure File Sync](#task-7-validate-dfs-with-azure-file-sync) on CL2

    > What is the content of the storage account's finance share?

    > What is the content of the Finance share on VN2-SRV1?

1. [Remove server endpoints](#task-8-remove-server-endpoints)

### Task 1: Remove existing content in shares

Perform this task on CL1.

1. In File Explorer, navigate to **\\\\VN2-SRV1\\Finance**.
1. In Finance, delete all files and folders.

Repeat this task for **\\\\VN2-SRV1\\IT** and **\\\\VN2-SRV1\\Marketing**.

### Task 2: Create a Storage Sync Service and register server using Windows Admin Center

Perform this task on CL1.

1. Open **Microsoft Edge** and navigate to <https://admincenter>.
1. In Windows Admin Center, on the connections page, click **vn1-srv10.ad.adatum.com**.
1. Connected to vn1-srv10.ad.adatum.com, under **Tools**, click **Azure File Sync**.
1. In Azure File Sync, click **Set up**.
1. In the pane Set up Azure File Sync, under **Sync with this Azure region**, select a region close to you, e.g., **West Europe**.
1. Under **Azure settings**, click **Edit**.
1. Under **Subscription**, select the correct subscription.
1. Under **Resource group**, click **Create new** and type **WinFSM**.
1. Under **Storage Sync Service**, ensure **Create new** is selected.

    Take a note of the name.

1. Click **Set up**.

    The setup take less than 5 minutes.

1. After the message You're all set! appears, click **Close**.

### Task 3: Download Azure File Sync agent

Perform this task on CL1.

1. Open **Microsoft Edge**, navigate to <https://download.microsoft.com/download/9108ca79-ba24-49bc-9aa6-a66c4fe28519/StorageSyncAgent_WS2025.msi>
1. On the download page of Azure File Sync Agent, click **Download**.
1. In Choose the download you want, activate **StorageSyncAgent_WS2025.msi** and click **Next**.
1. Copy the downloaded file **StorageSyncAgent_WS2025.msi** to **\\\\VN1-SRV10\\IT**.

### Task 4: Register an additional server

Perform this task on VN2-SRV1.

1. Sign in as **ad\\Administrator**.
1. Open **Server Manager**.
1. In Server Manager, click **Local Server**.
1. In Local Server, beside **IE Enhanced Security Configuration**, click **On**.
1. In Internet Explorer Enhanced Security Configuration, under **Administrators**, click **Off** and click **OK**.
1. Open **\\\\VN1-SRV10\\IT\StorageSyncAgent_WS2025.msi**.
1. In the message box Open File - Security Warning, click **Run**.
1. In Storage Sync Agent Setup, on page Welcome to the Storage Sync Agent Setup Wizard, click **Next**.
1. On page End-User License Agreement, ensure **I accept the terms in the License Agreement** is activated and click **Next**.
1. On page Feature Selection, ensure **Azure File Sync** is activated and click **Next**.
1. On page Proxy settings, ensure **Use the existing proxy settings configured on the server** is selected and click **Next**.
1. On page Microsoft Update, click **Next**.
1. On page Ready to install Storage Sync Agent, click **Install**.

    Wait for the setup to complete. This will take less than 2 minutes.

1. On page Completed the Storage Sync Agent Setup, click **Finish**.

    A new app **Azure Storage Sync Agent Updater** will launch.

1. In Azure File Sync - Agent Update, click **OK**.
1. On page Sign in and register this server, under **Azure Environment**, ensure **AzureCloud** is selected and click **Sign in**.
1. Sign in to your Azure account.
1. On page Choose a Storage Sync Service, click the **Azure Subscription**, **Resource Group**, and **Storage Sync Service**, you used in this exercise and click **Register**.
1. On page Registration successful, click **Close**.

### Task 5: Sync folder

Perform this task on CL1.

1. On **VN1-SRV10**, create a sync group **Finance** with the local folder **D:\\Shares\\Finance**, the Azure file share **finance**, and the resource group **WinFSM**. Use a new storage account with a globally unique name, for example the first letters of your first and last name, followed by **dfs**, the performance **Standard**, and the redundancy **Geo-redundant storage (GRS)**.

    [Creating an Azure File Sync sync group](../General/Creating-an-Azure-File-Sync-sync-group.md)

1. If you created the sync group using the Azure portal or PowerShell, add the server endpoint **D:\\Shares\\Finance** on **VN1-SRV10** and let the server overwrite the content in the Azure file share (server authoritative).

    [Adding an Azure File Sync server endpoint](../General/Adding-an-Azure-File-Sync-server-endpoint.md)

If time permits, repeat this task for the IT and Marketing shares.

### Task 6: Add server endpoint

Perform this task on CL1.

1. In the sync group **Finance**, add the server endpoint **C:\\Shares\\Finance** on **VN2-SRV1**.

    [Adding an Azure File Sync server endpoint](../General/Adding-an-Azure-File-Sync-server-endpoint.md)

If time permits, repeat this task for the IT and Marketing sync groups.

### Task 7: Validate DFS with Azure File Sync

Perform this task on CL2.

1. Open **Microsoft Edge**, navigate to <https://portal.azure.com> and sign in if necessary.
1. In the search box at the top, type the name of the storage account, you created in this exercise.
1. In the storage account, under **Data storage**, click **File shares**.
1. In File shares, click **finance**.

    > You should see the same files as in \\\\VN1-SRV10\\Finance.

1. In \\\\ad.adatum.com\\Company Data\\Departments, in the context-menu of **Finance**, click **Properties**.
1. In Finance Properties, click the tab **DFS**.

    > The active path should be \\\\VN2-SRV1.ad.adatum.com\\Company Data\\Departments\\Finance.

1. Click **Cancel**.
1. In **File Explorer**, in \\\\ad.adatum.com\\Company Data\\Departments, double-click **Finance**.

    > The content of the folder Finance should be the same as in the share on \\\\VN1-SRV10\\Finance.

If time permits, repeat from step 4 for the Marketing and IT shares.

### Task 8: Remove server endpoints

Perform this task on CL1.

1. Remove the server endpoints of **VN1-SRV10** and **VN2-SRV1** from the sync group **Finance**.

    [Removing an Azure File Sync server endpoint](../General/Removing-an-Azure-File-Sync-server-endpoint.md)

Repeat this task for the other sync groups.
