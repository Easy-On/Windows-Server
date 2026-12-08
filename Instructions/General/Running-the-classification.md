# Running the classification

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, expand **Classification Management** and click **Classification Rules**.
1. In the context menu of **Classification Rules**, click **Run Classification With All Rules Now...**
1. In Run Classification, click **Run classification in the background** and click **OK**.
1. In the bottom pane, wait until **Status** changes to **Running** and is empty again and **Current processing** reads **Not running**.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Start the classification.

    ````powershell
    Start-FsrmClassification
    ````

1. Retrieve the status of the classification.

    ````powershell
    Get-FsrmClassification
    ````

    Repeat this step until **Status** changes from **Queued** to **NotRunning**.

## References

[Start-FsrmClassification](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/start-fsrmclassification)
