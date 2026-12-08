# Creating file screens

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, expand **File Screening Management** and click **File Screens**.
1. To create a file screen, in the context menu of **File Screens**, click **Create File Screen...**
1. In Create File Screen, in **File screen path**, type the path or click **Browse...** and select the folder.
1. Under **Derive properties from this file screen template (recommended)**, click the template and click **Create**.
1. To create an exception, in the context menu of **File Screens**, click **Create File Screen Exception...**
1. In Create File Screen Exception, in **Exception path**, type the path or click **Browse...** and select the folder.
1. Under **File groups**, activate the checkboxes of the file groups to allow and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Create the file screen and, if required, the exception.

    ````powershell
    $path = '' # Between the quotes insert the local path of the folder to screen
    $template = '' # Between the quotes insert the name of the file screen template
    $exceptionPath = '' # Between the quotes insert the local path of the exception folder
    $includeGroup = '' # Between the quotes insert the name of the file group to allow

    New-FsrmFileScreen -Path $path -Template $template
    New-FsrmFileScreenException -Path $exceptionPath -IncludeGroup $includeGroup
    ````

## References

[Create a File Screen](https://learn.microsoft.com/en-us/windows-server/storage/fsrm/create-file-screen)

[New-FsrmFileScreen](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/new-fsrmfilescreen)
