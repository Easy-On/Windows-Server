# Viewing the permissions of a folder

## Desktop experience

1. Open **File Explorer**.
1. In File Explorer, navigate to the folder, for example **\\\\\<Server name\>\\\<Share name\>**.
1. In the context menu of the folder, click **Properties**.
1. In the folder properties, click the tab **Security**.
1. Click each entry to view its permissions. To see all details, click **Advanced**.

## PowerShell

1. Open **Terminal**.
1. Retrieve the permissions of the folder and the permissions of the share.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the file server
    $path = '' # Between the quotes insert the local path of the folder
    $shareName = '' # Between the quotes insert the name of the share

    Invoke-Command -ComputerName $computerName -ScriptBlock {
        (Get-Acl -Path $using:path).Access
        Get-SmbShareAccess -Name $using:shareName
    }
    ````

## References

[Get-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl)
