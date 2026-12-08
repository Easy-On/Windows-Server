# Creating DNS host records

## Desktop experience

1. Open **DNS**.
1. If necessary, connect to the DNS server.

    [Connecting the DNS console to a server](./Connecting-the-DNS-console-to-a-server.md)

1. In DNS Manager, expand the server, **Forward Lookup Zones**, and click the zone.
1. In the context menu of the zone, click **New Host (A or AAAA)...**
1. In New Host, in **Name**, type the name of the host and, in **IP address**, type the IP address. Click **Add Host**.
1. In the message box The host record ... was successfully created, click **OK**.

    Repeat the last 2 steps for every host record.

1. In New Host, click **Done**.

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. If necessary, install the extension **DNS**.

    [Installing extensions in Windows Admin Center](./Installing-extensions-in-Windows-Admin-Center.md)

1. If necessary, add the DNS server to Windows Admin Center.

    [Adding servers to Windows Admin Center](./Adding-servers-to-Windows-Admin-Center.md)

1. In Windows Admin Center, click the DNS server.
1. In the server page, under **Tools**, click **DNS**.
1. Under DNS, click the zone and click **+ Create a new DNS record**.
1. In the pane Create a new DNS record, in **Record type**, click **A**. Type the name and the IP address and click **Create**.

## PowerShell

1. Open **Terminal**.
1. Create the host record.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the DNS server
    $zoneName = '' # Between the quotes insert the name of the zone
    $name = '' # Between the quotes insert the name of the host
    $ipv4Address = '' # Between the quotes insert the IPv4 address

    $cimSession = New-CimSession -ComputerName $computerName
    Add-DnsServerResourceRecordA `
        -Name $name `
        -ZoneName $zoneName `
        -IPv4Address $ipv4Address `
        -CimSession $cimSession
    Remove-CimSession -CimSession $cimSession
    ````

## References

[Add-DnsServerResourceRecordA](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecorda)
