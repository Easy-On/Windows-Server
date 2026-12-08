# Viewing the files of an Azure file share

## Azure portal

1. Navigate to the **Azure portal** <https://portal.azure.com> and sign in if necessary.
1. In the search box at the top, type the name of the storage account and click it.
1. In the storage account, under **Data storage**, click **File shares**.
1. In File shares, click the file share.

## PowerShell

1. Open **Terminal**.
1. List the files of the Azure file share.

    ````powershell
    $resourceGroupName = '' # Between the quotes insert the name of the resource group
    $storageAccountName = '' # Between the quotes insert the name of the storage account
    $shareName = '' # Between the quotes insert the name of the file share

    Connect-AzAccount
    $storageAccount = Get-AzStorageAccount `
        -ResourceGroupName $resourceGroupName `
        -Name $storageAccountName
    Get-AzStorageFile -ShareName $shareName -Context $storageAccount.Context
    Disconnect-AzAccount
    ````

## References

[Get-AzStorageFile](https://learn.microsoft.com/en-us/powershell/module/az.storage/get-azstoragefile)
