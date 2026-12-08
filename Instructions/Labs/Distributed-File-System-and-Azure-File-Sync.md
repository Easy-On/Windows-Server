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

1. On **CL1**, install the role service **DFS Namespaces** (```FS-DFS-Namespace```) on **VN1-SRV6**.

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

1. On **CL1**, create a domain-based namespace with the name **Company Data** in the domain **ad.adatum.com** on the namespace server **VN1-SRV6**. Enable Windows Server 2008 mode.

    [Creating a domain-based DFS namespace](../General/Creating-a-domain-based-DFS-namespace.md)

1. On **CL1**, in the namespace **\\\\ad.adatum.com\\Company Data**, create the folder **Departments** without a folder target.

    [Creating DFS folders](../General/Creating-DFS-folders.md)

1. On **CL1**, in the folder **Departments**, create the folders **Finance**, **IT**, and **Marketing** with the following folder targets.

    | Folder    | Folder target            |
    |-----------|--------------------------|
    | Finance   | \\\\VN1-SRV10\\Finance   |
    | IT        | \\\\VN1-SRV10\\IT        |
    | Marketing | \\\\VN1-SRV10\\Marketing |

    [Creating DFS folders](../General/Creating-DFS-folders.md)

1. On **CL1**, view the active target of the folders **Departments** and **IT** in the namespace **\\\\ad.adatum.com\\Company Data**. Open the folder **IT**.

    [Viewing the active target of a DFS folder](../General/Viewing-the-active-target-of-a-DFS-folder.md)

    > What is the actual location of \\\\ad.adatum.com\\Company Data\\Departments? It is \\\\vn1-srv6.ad.adatum.com\\Company Data.

    > What is the actual location of \\\\ad.adatum.com\\Company Data\\IT? It is \\\\vn1-srv10\\IT.

    > What is the content of \\\\ad.adatum.com\\Company Data\\IT? It is the same as in the share on \\\\vn1-srv10\\IT.

## Exercise 2: Replicating files with DFS-R and adding DFS targets

1. On **CL1**, create the sites **VNet1** (rename **Default-First-Site-Name**), **VNet2**, and **VNet3** in the site link **DEFAULTIPSITELINK** and the subnets **10.1.1.0/24** (VNet1), **10.1.2.0/24** (VNet2), and **10.1.3.0/24** (VNet3).

    [Creating Active Directory sites and subnets](../General/Creating-Active-Directory-sites-and-subnets.md)

1. Restart **VN1-SRV6**, **VN1-SRV10**, **VN2-SRV1**, **CL2**, and then **CL1**, so that the computers recognize their new sites. After the restart of CL1, sign in as **ad\\Administrator**.

    [Restarting a server](../General/Restarting-a-server.md)

1. On **CL1**, install the role service **DFS Namespaces** (```FS-DFS-Namespace```) on **VN2-SRV1**.

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

1. On **CL1**, install the role service **DFS Replication** (```FS-DFS-Replication```) on **VN1-SRV10** and **VN2-SRV1**.

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

1. On **CL1**, add **VN2-SRV1** as namespace server to the namespace **\\\\ad.adatum.com\\Company Data**.

    [Adding a namespace server](../General/Adding-a-namespace-server.md)

    > You should see two namespace servers \\\\VN1-SRV6.ad.adatum.com\\Company Data and \\\\VN2-SRV1.ad.adatum.com\\Company Data.

1. On **CL1**, create the folders **C:\\Shares\\Finance**, **C:\\Shares\\IT**, and **C:\\Shares\\Marketing** on **VN2-SRV1**.

    [Creating folders](../General/Creating-folders.md)

1. On **CL1**, create a multipurpose replication group **Department folders** with the members **VN1-SRV10** and **VN2-SRV1**, the full mesh topology, continuous replication with full bandwidth, and **VN1-SRV10** as primary member. Replicate the following folders.

    | Replicated folder | Path on VN1-SRV10     | Path on VN2-SRV1      |
    |-------------------|-----------------------|-----------------------|
    | Finance           | D:\\Shares\\Finance   | C:\\Shares\\Finance   |
    | IT                | D:\\Shares\\IT        | C:\\Shares\\IT        |
    | Marketing         | D:\\Shares\\Marketing | C:\\Shares\\Marketing |

    [Creating a DFS replication group](../General/Creating-a-DFS-replication-group.md)

    After a few moments, you should see the same files in **\\\\VN2-SRV1\\C$\\Shares\\Finance** as in **\\\\VN1-SRV10\\Finance**. You may check the folders **IT** and **Marketing** as well.

1. On **CL1**, create the shares **Finance**, **IT**, and **Marketing** on **VN2-SRV1** for the folders **C:\\Shares\\Finance**, **C:\\Shares\\IT**, and **C:\\Shares\\Marketing**. Use the following share permissions and remove the permission for **Everyone**.

    | Account               | Permission   |
    |-----------------------|--------------|
    | Administrators        | Full Control |
    | \<Share name\> Modify | Change       |
    | \<Share name\> Read   | Read         |

    [Creating shares](../General/Creating-shares.md)

1. On **CL1**, add the folder targets **\\\\VN2-SRV1\\Finance**, **\\\\VN2-SRV1\\IT**, and **\\\\VN2-SRV1\\Marketing** to the folders **Finance**, **IT**, and **Marketing** in the folder **Departments**. Do not create a replication group, as you created it in the previous step.

    [Adding a DFS folder target](../General/Adding-a-DFS-folder-target.md)

1. On **CL2**, sign in as **ad\\Administrator** and view the active targets of the folders **Departments** and **IT** in the namespace **\\\\ad.adatum.com\\Company Data**. Open the folder **IT**. If time permits, check the folders **Finance** and **Marketing**.

    [Viewing the active target of a DFS folder](../General/Viewing-the-active-target-of-a-DFS-folder.md)

    > What is the active path of \\\\ad.adatum.com\\Company Data? It is \\\\VN2-SRV1.ad.adatum.com\\Company Data.

    > What is the active path of \\\\ad.adatum.com\\Company Data\\Departments\\IT? It is \\\\VN2-SRV1.ad.adatum.com\\Company Data\\Departments\\IT.

    > What is the content of \\\\ad.adatum.com\\Company Data\\Departments\\IT? It is the same as in the share on \\\\VN1-SRV10\\IT.

1. On **CL1**, remove the replication group **Department folders**.

    [Removing a DFS replication group](../General/Removing-a-DFS-replication-group.md)

## Exercise 3: Replicating files with Azure File Sync

1. On **CL1**, delete all files and folders in the shares **\\\\VN2-SRV1\\Finance**, **\\\\VN2-SRV1\\IT**, and **\\\\VN2-SRV1\\Marketing**.

    [Deleting files and folders](../General/Deleting-files-and-folders.md)

1. On **CL1**, set up Azure File Sync on **VN1-SRV10**. Select an Azure region close to you, for example **West Europe**, create the resource group **WinFSM**, and create a new Storage Sync Service. Take a note of the name of the Storage Sync Service.

    [Setting up Azure File Sync using Windows Admin Center](../General/Setting-up-Azure-File-Sync-using-Windows-Admin-Center.md)

1. On **CL1**, download the Azure File Sync agent <https://download.microsoft.com/download/9108ca79-ba24-49bc-9aa6-a66c4fe28519/StorageSyncAgent_WS2025.msi> and copy **StorageSyncAgent_WS2025.msi** to **\\\\VN1-SRV10\\IT**.

1. On **VN2-SRV1**, sign in as **ad\\Administrator** and register the server with the Storage Sync Service, using the agent from **\\\\VN1-SRV10\\IT\\StorageSyncAgent_WS2025.msi**, the subscription, the resource group **WinFSM**, and the Storage Sync Service of the previous steps.

    [Registering a server with Azure File Sync](../General/Registering-a-server-with-Azure-File-Sync.md)

1. On **CL1**, create the sync group **Finance** for the folder **D:\\Shares\\Finance** on **VN1-SRV10**, with the new Azure file share **finance** in the resource group **WinFSM**. Create a new storage account with a globally unique name, for example the first letters of your first and last name followed by **dfs**, with the performance **Standard** and the redundancy **Geo-redundant storage (GRS)**. If you do not use Windows Admin Center, add the server endpoint **D:\\Shares\\Finance** of **VN1-SRV10** and let the server overwrite the content of the Azure file share. If time permits, repeat this step for the shares **IT** and **Marketing**.

    [Creating an Azure File Sync sync group](../General/Creating-an-Azure-File-Sync-sync-group.md)

    If you do not use Windows Admin Center:

    [Adding an Azure File Sync server endpoint](../General/Adding-an-Azure-File-Sync-server-endpoint.md)

1. On **CL1**, in the sync group **Finance**, add the server endpoint **C:\\Shares\\Finance** on **VN2-SRV1**. If time permits, repeat this step for the sync groups **IT** and **Marketing**.

    [Adding an Azure File Sync server endpoint](../General/Adding-an-Azure-File-Sync-server-endpoint.md)

1. On **CL2**, sign in using the Azure portal, view the files in the Azure file share **finance**, and view the active target of the folder **Finance** in the namespace **\\\\ad.adatum.com\\Company Data\\Departments**. Open the folder **Finance**. If time permits, check the folders **Marketing** and **IT**.

    [Viewing the files of an Azure file share](../General/Viewing-the-files-of-an-Azure-file-share.md)

    [Viewing the active target of a DFS folder](../General/Viewing-the-active-target-of-a-DFS-folder.md)

    > What is the content of the storage account's finance share? You should see the same files as in \\\\VN1-SRV10\\Finance.

    > What is the content of the Finance share on VN2-SRV1? You should see the same files as in \\\\VN1-SRV10\\Finance. The active path should be \\\\VN2-SRV1.ad.adatum.com\\Company Data\\Departments\\Finance.

1. On **CL1**, remove the server endpoints of **VN1-SRV10** and **VN2-SRV1** from the sync group **Finance**. Repeat this step for the other sync groups.

    [Removing an Azure File Sync server endpoint](../General/Removing-an-Azure-File-Sync-server-endpoint.md)

