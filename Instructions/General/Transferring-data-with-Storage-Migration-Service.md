# Transferring data with Storage Migration Service

*Important:* The inventory of the source server must be completed.

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. In Windows Admin Center, click the orchestrator server.
1. In the server page, under **Tools**, click **Storage Migration Service**.
1. Under Storage Migration Service, click the migration job.
1. Under 2 Transfer data, on page Enter credentials for the destination devices, type the credentials of an administrator of the destination server and click **Next**.
1. On the page of the source server, ensure **Use an existing server or VM** is selected. Under **Destination device**, type the name of the destination server and click **Scan**.

    Wait for the scan to complete. This takes about a minute or two.

1. Under **Map each source volume to a destination volume**, in the row of the source volume, in the column **Destination volume**, click the destination volume. Click **Next**.

    After you clicked Next, it may take a minute for the wizard to proceed.

1. On page Adjust settings, under **Validation method (checksum) for transmitted files**, click the validation method. Review the other settings and click **Next**.

    On page Install required features, wait for the installation to finish. This takes about a minute.

1. On page Validate devices, click **Validate**.

    Wait for the validation to finish. The column **Validation** should show **Pass**. If it shows a warning, you may still proceed.

1. Click **Next**.
1. On page Start the transfer, click **Start transfer**.

    After you click Start transfer, it may take up to a minute for the user interface to update. Wait for the transfer to finish. You can explore the details in the bottom pane.

1. Click **Next**.

## References

[Migrate a file server by using Storage Migration Service](https://learn.microsoft.com/en-us/windows-server/storage/storage-migration-service/migrate-data)
