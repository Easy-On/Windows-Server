# Creating Active Directory sites and subnets

## Desktop experience

1. Open **Active Directory Sites and Services**.
1. In Active Directory Sites and Services, expand **Sites**.
1. In the context menu of **Sites**, click **New Site...**
1. In New Object - Site, in **Name**, type the name of the site, click a site link, and click **OK**.
1. If a message box Active Directory Domain Services appears, click **OK**.
1. In Active Directory Sites and Services, in the context menu of **Subnets**, click **New Subnet...**
1. In New Object - Subnet, in **Prefix**, type the subnet in CIDR notation, click the site, and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Create the site and the subnet.

    ````powershell
    $siteName = '' # Between the quotes insert the name of the site
    $subnet = '' # Between the quotes insert the subnet, e.g. 10.1.2.0/24

    New-ADReplicationSite -Name $siteName
    New-ADReplicationSubnet -Name $subnet -Site $siteName
    ````

    *Note:* To rename the existing site **Default-First-Site-Name**, execute **Get-ADReplicationSite -Identity Default-First-Site-Name | Rename-ADObject -NewName \<New name\>**.

## References

[Create a Site (Windows Server)](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc781496(v=ws.10))

[New-ADReplicationSite](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adreplicationsite)
