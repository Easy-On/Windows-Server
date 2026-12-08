# Copying files and folders

## Desktop experience

1. Open **File Explorer**.
1. In File Explorer, navigate to the source folder and select the files and folders to copy.
1. In the toolbar, click **Copy**.
1. Navigate to the destination folder and, in the toolbar, click **Paste**.
1. If an error message appears, read it.

## PowerShell

1. Open **Terminal**.
1. Copy the files and folders.

    ````powershell
    $source = '' # Between the quotes insert the path of the source, e.g. \\VN1-SRV10\IT\*
    $destination = '' # Between the quotes insert the path of the destination

    Copy-Item -Path $source -Destination $destination -Recurse -Force
    ````

## References

[Copy-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/copy-item)
