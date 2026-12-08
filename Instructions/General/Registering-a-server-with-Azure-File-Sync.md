# Registering a server with Azure File Sync

*Important:* A Storage Sync Service must exist.

## Desktop experience

1. On the server to register, open **Server Manager**.
1. In Server Manager, click **Local Server**.
1. If the internet browser cannot sign in, beside **IE Enhanced Security Configuration**, click **On**. In Internet Explorer Enhanced Security Configuration, under **Administrators**, click **Off** and click **OK**.
1. Download the Azure File Sync agent for your Windows Server version from the Microsoft Download Center <https://www.microsoft.com/en-us/download/details.aspx?id=57159> and copy it to the server.
1. Open the installer **StorageSyncAgent_\<Version\>.msi**.
1. In the message box Open File - Security Warning, click **Run**.
1. In Storage Sync Agent Setup, on page Welcome to the Storage Sync Agent Setup Wizard, click **Next**.
1. On page End-User License Agreement, ensure **I accept the terms in the License Agreement** is activated and click **Next**.
1. On page Feature Selection, ensure **Azure File Sync** is activated and click **Next**.
1. On page Proxy settings, ensure **Use the existing proxy settings configured on the server** is selected and click **Next**.
1. On page Microsoft Update, click **Next**.
1. On page Ready to install Storage Sync Agent, click **Install**.

    Wait for the setup to complete. This takes less than 2 minutes.

1. On page Completed the Storage Sync Agent Setup Wizard, click **Finish**.

    The app **Azure Storage Sync Agent Updater** starts.

1. In Azure File Sync - Agent Update, click **OK**.
1. On page Sign in and register this server, under **Azure Environment**, ensure **AzureCloud** is selected and click **Sign in**.
1. Sign in to your Azure account.
1. On page Choose a Storage Sync Service, select the **Azure Subscription**, the **Resource Group**, and the **Storage Sync Service**, and click **Register**.
1. On page Registration successful, click **Close**.

## PowerShell

1. On the server to register, run **Windows PowerShell** as Administrator.
1. Install the agent. Replace the path with the path of the downloaded installer.

    ````powershell
    $installer = '' # Between the quotes insert the path of StorageSyncAgent_<Version>.msi
    Start-Process -FilePath msiexec.exe -ArgumentList "/i `"$installer`" /qn" -Wait
    ````

1. Register the server.

    ````powershell
    $resourceGroupName = '' # Between the quotes insert the name of the resource group
    $storageSyncServiceName = '' # Between the quotes insert the name of the Storage Sync Service

    Connect-AzAccount
    Register-AzStorageSyncServer `
        -ResourceGroupName $resourceGroupName `
        -StorageSyncServiceName $storageSyncServiceName
    Disconnect-AzAccount
    ````

## References

[Install the Azure File Sync agent](https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-deployment-guide)

[Register-AzStorageSyncServer](https://learn.microsoft.com/en-us/powershell/module/az.storagesync/register-azstoragesyncserver)
