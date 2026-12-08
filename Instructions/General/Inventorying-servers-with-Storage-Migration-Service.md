# Inventorying servers with Storage Migration Service

*Important:* Storage Migration Service is managed using Windows Admin Center. The feature **Storage Migration Service** must be installed on the orchestrator server.

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. If necessary, add the orchestrator server to Windows Admin Center.

    [Adding servers to Windows Admin Center](./Adding-servers-to-Windows-Admin-Center.md)

1. In Windows Admin Center, click the orchestrator server.
1. In the server page, under **Tools**, click **Storage Migration Service**.
1. If the dialog Migrate storage in three steps appears, activate **Don't show this again** and click **Close**.
1. Under Storage Migration Service, click **+ New Job**.
1. In the pane New job, in **Job name**, type the name of the job. Under **Source devices**, select the type of the source and click **OK**.
1. Under 1 Inventory servers, on page Check the prerequisites, click **Next**.
1. On page Enter credentials for the devices you want to migrate from, type the credentials of an administrator of the source servers. Activate or deactivate **Include administrative shares** and **Migrate from failover clusters** as required. Click **Next**.

    On page Install required tools, wait for the installation to finish. This takes about a minute.

1. Click **Next**.
1. On page Add and scan devices, click **Add a device**.
1. In the pane Add source device, in **Name**, type the name of the source server and click **Add**.
1. On page Add and scan devices, click the source server and click **Start scan**.

    Wait for the scan to finish. This takes about a minute. You can explore the details in the bottom pane.

1. Click **Next**.

## References

[Migrate a file server by using Storage Migration Service](https://learn.microsoft.com/en-us/windows-server/storage/storage-migration-service/migrate-data)
