# Adding an Azure File Sync server endpoint

*Important:* The server must be registered with the Storage Sync Service.

## Azure portal

1. Navigate to the **Azure portal** <https://portal.azure.com> and sign in if necessary.
1. In the search box at the top, type **Storage Sync Services** and click **Storage Sync Services**.
1. Click the Storage Sync Service.
1. Under **Sync**, click **Sync groups** and click the sync group.
1. In the sync group, click **Add server endpoint**.
1. In the pane Add server endpoint, under **Registered server**, click the server. In **Path**, type the local path of the folder.
1. If the server contains the original content, expand **Initial Sync** and click **Authoritatively overwrite files and folders in the Azure file share with content in this server's path. This option avoids file conflicts**.
1. Click **Create**.

    Wait for the server endpoint to provision. This takes less than a minute.

## PowerShell

1. Open **Terminal**.
1. Sign in to Azure.

    ````powershell
    Connect-AzAccount
    ````

1. Create the server endpoint.

    ````powershell
    $resourceGroupName = '' # Between the quotes insert the name of the resource group
    $storageSyncServiceName = '' # Between the quotes insert the name of the Storage Sync Service
    $syncGroupName = '' # Between the quotes insert the name of the sync group
    $serverName = '' # Between the quotes insert the FQDN of the registered server
    $serverLocalPath = '' # Between the quotes insert the local path of the folder

    $registeredServer = Get-AzStorageSyncServer `
        -ResourceGroupName $resourceGroupName `
        -StorageSyncServiceName $storageSyncServiceName |
    Where-Object { $PSItem.FriendlyName -eq $serverName }

    New-AzStorageSyncServerEndpoint `
        -ResourceGroupName $resourceGroupName `
        -StorageSyncServiceName $storageSyncServiceName `
        -SyncGroupName $syncGroupName `
        -Name $serverName `
        -ServerResourceId $registeredServer.ResourceId `
        -ServerLocalPath $serverLocalPath
    ````

    *Note:* If the server contains the original content, add the parameter **-InitialUploadPolicy ServerAuthoritative**.

1. Sign out from Azure.

    ````powershell
    Disconnect-AzAccount
    ````

## References

[Add a server endpoint](https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-server-endpoint-create)

[New-AzStorageSyncServerEndpoint](https://learn.microsoft.com/en-us/powershell/module/az.storagesync/new-azstoragesyncserverendpoint)
