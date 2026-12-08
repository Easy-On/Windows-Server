# Removing an Azure File Sync server endpoint

## Azure portal

1. Navigate to the **Azure portal** <https://portal.azure.com> and sign in if necessary.
1. In the search box at the top, type **Storage Sync Services** and click **Storage Sync Services**.
1. Click the Storage Sync Service.
1. Under **Sync**, click **Sync groups** and click the sync group.
1. In the sync group, under **Server endpoints**, click the server endpoint.
1. In the pane Server Endpoint Properties, click **Delete**.
1. In Delete server endpoint, click **I want to delete my server endpoint and stop using this Azure file share**.
1. On the tab Confirmation, review the steps, activate **I'm ready to delete the server endpoint**, and click **Delete**.

## PowerShell

1. Open **Terminal**.
1. Sign in to Azure.

    ````powershell
    Connect-AzAccount
    ````

1. Remove the server endpoint.

    ````powershell
    $resourceGroupName = '' # Between the quotes insert the name of the resource group
    $storageSyncServiceName = '' # Between the quotes insert the name of the Storage Sync Service
    $syncGroupName = '' # Between the quotes insert the name of the sync group
    $name = '' # Between the quotes insert the name of the server endpoint

    Remove-AzStorageSyncServerEndpoint `
        -ResourceGroupName $resourceGroupName `
        -StorageSyncServiceName $storageSyncServiceName `
        -SyncGroupName $syncGroupName `
        -Name $name
    ````

1. Sign out from Azure.

    ````powershell
    Disconnect-AzAccount
    ````

## References

[Deprovision or delete your Azure File Sync server endpoint](https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-server-endpoint-delete)
