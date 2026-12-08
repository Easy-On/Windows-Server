# Setting up Azure File Sync using Windows Admin Center

*Important:* You need an Azure subscription in which you can create resources.

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. If necessary, add the server to Windows Admin Center.

    [Adding servers to Windows Admin Center](./Adding-servers-to-Windows-Admin-Center.md)

1. In Windows Admin Center, click the server.
1. In the server page, under **Tools**, click **Azure File Sync**.
1. In Azure File Sync, click **Set up**.
1. In the pane Set up Azure File Sync, under **Sync with this Azure region**, select the Azure region.
1. Under **Azure settings**, click **Edit**.
1. Under **Subscription**, select the subscription.
1. Under **Resource group**, click **Create new** and type the name of the resource group, or select an existing one.
1. Under **Storage Sync Service**, ensure **Create new** is selected. Take a note of the name.
1. Click **Set up**.

    The setup takes less than 5 minutes.

1. After the message You're all set! appears, click **Close**.

## References

[Deploy Azure File Sync](https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-deployment-guide)
