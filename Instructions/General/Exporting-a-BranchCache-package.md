# Exporting a BranchCache package

*Important:* The role service **BranchCache for Network Files** must be installed on the content server.

## PowerShell

1. Open **Terminal**.
1. Create a CIM session to the content server.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the content server
    $cimSession = New-CimSession -ComputerName $computerName
    ````

1. Generate the hashes and stage the data of the folder.

    ````powershell
    $path = '' # Between the quotes insert the local path of the folder
    Publish-BCFileContent -CimSession $cimSession -StageData -Path $path -Recurse
    ````

1. Export the BranchCache package.

    ````powershell
    $destination = '' # Between the quotes insert the local path for the package
    Export-BCCachePackage -CimSession $cimSession -Destination $destination
    ````

1. Remove the CIM session.

    ````powershell
    Remove-CimSession -CimSession $cimSession
    ````

## References

[Export-BCCachePackage](https://learn.microsoft.com/en-us/powershell/module/branchcache/export-bccachepackage)
