# Creating an Azure File Sync sync group

*Important:* The server must be registered with a Storage Sync Service. A sync group needs exactly one cloud endpoint, which is an Azure file share in a storage account.

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. If necessary, add the server to Windows Admin Center.

    [Adding servers to Windows Admin Center](./Adding-servers-to-Windows-Admin-Center.md)

1. In Windows Admin Center, click the server.
1. In the server page, under **Tools**, click **Azure File Sync**.
1. In Azure File Sync, click **Sync a folder**.
1. In the pane Sync a folder, under **Local folder name**, click **Browse**, select the folder, and click **OK**.
1. Under **Sync group**, ensure **Create new** is selected and type the name of the sync group.
1. Under **Azure file share to sync with**, ensure **Create new** is selected and type the name of the file share. Use only lower case characters.
1. Under **Resource group**, click the resource group.
1. Under **Storage account**, ensure **Create new** is selected and type a globally unique name. Use only lower case characters and digits.
1. Under **Storage performance**, select the performance and under **Data replication**, select the redundancy.
1. Click **Set up sync**.

## Azure portal

1. Navigate to the **Azure portal** <https://portal.azure.com> and sign in if necessary.
1. If necessary, create a storage account with an Azure file share.

    1. In the search box at the top, type **Storage accounts** and click **Storage accounts**.
    1. Click **Create**, select the subscription and resource group, type a globally unique **Storage account name** (lower case characters and digits only), select the region, performance, and redundancy, and click **Review + create**, **Create**.
    1. After the deployment completed, click **Go to resource**.
    1. Under **Data storage**, click **File shares**, **+ File share**.
    1. In the pane New file share, in **Name**, type the name of the file share and click **Create**.

1. In the search box at the top, type **Storage Sync Services** and click **Storage Sync Services**.
1. Click the Storage Sync Service.
1. Under **Sync**, click **Sync groups**, **+ Sync group**.
1. In Sync group, in **Sync group name**, type the name, select the subscription, click **Select storage account**, click the storage account, click the Azure file share, and click **Create**.

## PowerShell

1. Open **Terminal**.
1. Sign in to Azure.

    ````powershell
    Connect-AzAccount
    ````

1. Create the sync group and the cloud endpoint.

    ````powershell
    $resourceGroupName = '' # Between the quotes insert the name of the resource group
    $storageSyncServiceName = '' # Between the quotes insert the name of the Storage Sync Service
    $syncGroupName = '' # Between the quotes insert the name of the sync group
    $storageAccountName = '' # Between the quotes insert the name of the storage account
    $fileShareName = '' # Between the quotes insert the name of the Azure file share

    $storageAccount = Get-AzStorageAccount `
        -ResourceGroupName $resourceGroupName `
        -Name $storageAccountName

    New-AzRmStorageShare `
        -ResourceGroupName $resourceGroupName `
        -StorageAccountName $storageAccountName `
        -Name $fileShareName

    New-AzStorageSyncGroup `
        -ResourceGroupName $resourceGroupName `
        -StorageSyncServiceName $storageSyncServiceName `
        -Name $syncGroupName

    New-AzStorageSyncCloudEndpoint `
        -ResourceGroupName $resourceGroupName `
        -StorageSyncServiceName $storageSyncServiceName `
        -SyncGroupName $syncGroupName `
        -Name $fileShareName `
        -StorageAccountResourceId $storageAccount.Id `
        -AzureFileShareName $fileShareName
    ````

1. Sign out from Azure.

    ````powershell
    Disconnect-AzAccount
    ````

## References

[Deploy Azure File Sync](https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-deployment-guide)

[New-AzStorageSyncGroup](https://learn.microsoft.com/en-us/powershell/module/az.storagesync/new-azstoragesyncgroup)
