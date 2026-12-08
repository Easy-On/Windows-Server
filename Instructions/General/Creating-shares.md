# Creating shares

## Desktop experience

1. Open **Server Manager**.
1. If necessary, add the file server to Server Manager.

    [Adding servers to Server Manager](./Adding-servers-to-Server-Manager.md)

1. In Server Manager, click **File and Storage Services**, **Shares**.
1. In Shares, click **Tasks**, **New Share...**
1. In New Share Wizard, on page Select Profile, click **SMB Share - Quick** and click **Next >**.
1. On page Share Location, select the server and the volume, or type a custom path, and click **Next >**.
1. On page Share Name, in **Share name**, type the name and click **Next >**.
1. On page Other Settings, click **Next >**.
1. On page Permissions, click **Customize permissions...** if the share permissions must be changed, and click **Next >**.
1. On page Confirmation, click **Create**.
1. On page Results, click **Close**.

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. If necessary, add the file server to Windows Admin Center.

    [Adding servers to Windows Admin Center](./Adding-servers-to-Windows-Admin-Center.md)

1. In Windows Admin Center, click the file server.
1. In the server page, under **Tools**, click **Files & file sharing**.
1. Click the tab **File shares** and click **+ New share**.
1. In the pane New share, type the name and the local path of the share, select the access options, and click **Create**.

## PowerShell

1. Open **Terminal**.
1. Create the share.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the file server
    $name = '' # Between the quotes insert the name of the share
    $path = '' # Between the quotes insert the local path of the folder
    $readAccess = @() # Between the parentheses, insert the quoted names of the accounts with read access, separated by commas
    $fullAccess = @() # Between the parentheses, insert the quoted names of the accounts with full access, separated by commas
    $changeAccess = @() # Between the parentheses, insert the quoted names of the accounts with change access, separated by commas

    $cimSession = New-CimSession -ComputerName $computerName
    New-SmbShare `
        -Name $name `
        -Path $path `
        -ReadAccess $readAccess `
        -FullAccess $fullAccess `
        -ChangeAccess $changeAccess `
        -CimSession $cimSession
    Remove-CimSession -CimSession $cimSession
    ````

## References

[Create an SMB share](https://learn.microsoft.com/en-us/windows-server/storage/file-server/create-an-smb-share)

[New-SmbShare](https://learn.microsoft.com/en-us/powershell/module/smbshare/new-smbshare)
