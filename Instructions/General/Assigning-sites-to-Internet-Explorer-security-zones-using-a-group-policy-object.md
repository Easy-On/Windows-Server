# Assigning sites to Internet Explorer security zones using a group policy object

## Group Policy Management

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and click **Group Policy Objects**.
1. In the context menu of the group policy object, click **Edit**.
1. In Group Policy Management Editor, expand **User Configuration**, **Policies**, **Administrative Templates**, **Windows Components**, **Internet Explorer**, **Internet Control Panel**, and click **Security Page**.
1. In the right pane, double-click **Site to Zone Assignment List**.
1. In Site to Zone Assignment List, click **Enabled** and, under **Options**, click **Show...**
1. In Show Contents, in the column **Value name**, type the site, for example **https://\*.ad.adatum.com**. In the column **Value**, type the zone number and click **OK**.

    The zone numbers are 1 for Local intranet, 2 for Trusted sites, 3 for Internet, and 4 for Restricted sites.

1. In Site to Zone Assignment List, click **OK**.
1. Close **Group Policy Management Editor**.

## PowerShell

1. Run **Terminal** as Administrator.
1. Configure the site to zone assignment.

    ````powershell
    $name = '' # Between the quotes insert the name of the group policy object
    $site = '' # Between the quotes insert the site, e.g. https://*.ad.adatum.com
    $domain = '' # Between the quotes insert the domain of the site, e.g. adatum.com
    $subdomain = '' # Between the quotes insert the subdomain, e.g. *.ad
    $zone = 1 # Insert the zone number

    $key = 'HKCU\Software\Policies\Microsoft\Windows\CurrentVersion\Internet Settings'
    $gpo = Get-GPO -Name $name
    $gpo | Set-GPRegistryValue `
        -Key $key -ValueName 'ListBox_Support_ZoneMapKey' -Type DWord -Value 1
    $gpo | Set-GPRegistryValue `
        -Key "$key\ZoneMapKey" -ValueName $site -Type String -Value $zone
    $gpo | Set-GPRegistryValue `
        -Key "$key\ZoneMap\Domains\$domain\$subdomain" `
        -ValueName '' -Type DWord -Value $zone
    ````

## References

[Site to Zone Assignment List](https://learn.microsoft.com/en-us/previous-versions/troubleshoot/browsers/security-privacy/ie-security-zones-registry-entries)
