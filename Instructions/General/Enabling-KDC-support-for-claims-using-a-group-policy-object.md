# Enabling KDC support for claims using a group policy object

## Group Policy Management

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and click **Group Policy Objects**.
1. In the context menu of the group policy object, click **Edit**.
1. In Group Policy Management Editor, under **Computer Configuration**, expand **Policies**, **Administrative Templates**, **System**, and click **KDC**.
1. In the right pane, double-click **KDC support for claims, compound authentication and Kerberos armoring**.
1. In the properties, click **Enabled** and ensure that, under **Claims, compound authentication for Dynamic Access Control and Kerberos armoring options**, **Supported** is selected. Click **OK**.
1. Close **Group Policy Management Editor**.

## PowerShell

1. Run **Terminal** as Administrator.
1. Configure the policy settings.

    ````powershell
    $name = '' # Between the quotes insert the name of the group policy object
    $key = `
        'HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\KDC\Parameters'

    $gpo = Get-GPO -Name $name
    $gpo | Set-GPRegistryValue `
        -Key $key -ValueName 'EnableCbacAndArmor' -Type DWord -Value 1
    $gpo | Set-GPRegistryValue `
        -Key $key -ValueName 'CbacAndArmorLevel' -Type DWord -Value 1
    ````

## References

[Set-GPRegistryValue](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/set-gpregistryvalue)
