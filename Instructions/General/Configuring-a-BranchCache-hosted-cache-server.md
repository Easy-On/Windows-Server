# Configuring a BranchCache hosted cache server

*Important:* The feature **BranchCache** must be installed on the hosted cache server.

## PowerShell

1. Open **Terminal**.
1. Create a CIM session to the hosted cache server.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the hosted cache server
    $cimSession = New-CimSession -ComputerName $computerName
    ````

1. Configure the server as a hosted cache server and register a service connection point in Active Directory for automatic hosted cache server discovery by clients.

    ````powershell
    Enable-BCHostedServer -CimSession $cimSession -RegisterSCP
    ````

1. Verify the configuration.

    ````powershell
    Get-BCStatus -CimSession $cimSession
    ````

    Under **HostedCacheServerConfiguration**, **HostedCacheServerIsEnabled** and **HostedCacheScpRegistrationEnabled** should be **True**.

1. Remove the CIM session.

    ````powershell
    Remove-CimSession -CimSession $cimSession
    ````

## References

[Enable-BCHostedServer](https://learn.microsoft.com/en-us/powershell/module/branchcache/enable-bchostedserver)
