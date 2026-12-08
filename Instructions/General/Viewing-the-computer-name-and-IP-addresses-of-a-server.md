# Viewing the computer name and IP addresses of a server

## Desktop experience

1. Sign in to the server.
1. Open **Server Manager**.
1. In Server Manager, click **Local Server**.
1. In Properties, read the **Computer name** and the IP addresses of the network adapters.

## PowerShell

1. Open **Terminal**.
1. Retrieve the computer name and the IP addresses.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the server

    Invoke-Command -ComputerName $computerName -ScriptBlock {
        $env:COMPUTERNAME
        Get-NetIPAddress -AddressFamily IPv4 |
        Select-Object InterfaceAlias, IPAddress
    }
    ````

    *Note:* After a Storage Migration Service cutover, the source server is reachable by its new name or IP address only.

## References

[Get-NetIPAddress](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipaddress)
