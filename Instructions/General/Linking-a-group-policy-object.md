# Linking a group policy object

## Desktop experience

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and navigate to the domain or organizational unit to link the group policy object to.
1. In the context menu of the domain or organizational unit, click **Link an Existing GPO...**
1. In Select GPO, click the group policy object and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Link the group policy object.

    ````powershell
    $name = '' # Between the quotes insert the name of the group policy object
    <#
        Between the quotes insert the distinguished name of the domain or the
        organizational unit, e.g. ou=File Servers,ou=Servers,ou=Devices,dc=ad,dc=adatum,dc=com
    #>
    $target = ''
    New-GPLink -Name $name -Target $target
    ````

## References

[New-GPLink](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/new-gplink)
