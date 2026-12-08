# Cutting over to a new server with Storage Migration Service

*Important:* The transfer of the data must be completed.

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. In Windows Admin Center, click the orchestrator server.
1. In the server page, under **Tools**, click **Storage Migration Service**.
1. Under Storage Migration Service, click the migration job.
1. Under 3 Cut over to the new servers, on page Enter credentials, ensure **Stored credentials** is selected for the source and destination devices and click **Next**.
1. On the page of the source server, in the column **Destination network adapters**, select the destination network adapter for each source network adapter. Under the source network adapter, type the **IP address**, the **Subnet**, and the **Gateway**, the source server will use after the cutover.
1. On page Adjust settings, under **Enter AD credentials**, ensure **Stored credentials** is selected and click **Next**.
1. On page Validate devices, click **Validate**.

    Wait for the validation to finish. The column **Validation** should show **Pass**.

1. Click **Next**.
1. On page Cut over to the new servers, click **Start cutover**.

    Wait for the cutover to finish. The cutover takes a few minutes. The source and destination computers restart two times.

1. Click **Finish**.

## References

[Cut over to new servers using Storage Migration Service](https://learn.microsoft.com/en-us/windows-server/storage/storage-migration-service/cutover)
