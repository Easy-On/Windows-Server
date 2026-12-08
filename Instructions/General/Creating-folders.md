# Creating folders

## Desktop experience

1. Open **File Explorer**.
1. In File Explorer, navigate to the parent folder, for example **\\\\\<Server name\>\\C$**.
1. In the context menu of an empty area, click **New**, **Folder**.
1. Type the name of the folder and press ENTER.

## PowerShell

1. Open **Terminal**.
1. Create the folders.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the server
    $path = @() # Between the parentheses insert the quoted local paths of the folders, separated by commas

    Invoke-Command -ComputerName $computerName -ScriptBlock {
        $using:path | ForEach-Object {
            New-Item -Path $PSItem -ItemType Directory -Force
        }
    }
    ````

## References

[New-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item)
