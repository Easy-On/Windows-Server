# Importing a BranchCache package

*Important:* The server must be configured as hosted cache server.

## PowerShell

1. Open **Terminal**.
1. Create a remote PowerShell session to the hosted cache server.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the hosted cache server
    $pSSession = New-PSSession -ComputerName $computerName
    ````

1. Copy the package to the hosted cache server.

    ````powershell
    $source = '' # Between the quotes insert the UNC path of the package
    $destination = 'C:\' # Local path on the hosted cache server
    Copy-Item -Path $source -ToSession $pSSession -Destination $destination
    ````

1. Import the package and verify the status of the hosted cache server.

    ````powershell
    Invoke-Command -Session $pSSession -ScriptBlock {
        $package = '' # Between the quotes insert the local path of the package
        Import-BCCachePackage -Path $package
        Get-BCStatus
    }
    ````

    Under **DataCache**, **CurrentActiveCacheSize** shows the size of the imported data.

1. Remove the remote PowerShell session.

    ````powershell
    Remove-PSSession $pSSession
    ````

## References

[Import-BCCachePackage](https://learn.microsoft.com/en-us/powershell/module/branchcache/import-bccachepackage)
