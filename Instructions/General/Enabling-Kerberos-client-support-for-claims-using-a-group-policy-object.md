# Enabling Kerberos client support for claims using a group policy object

## Group Policy Management

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and click **Group Policy Objects**.
1. In the context menu of the group policy object, click **Edit**.
1. In Group Policy Management Editor, under **Computer Configuration**, expand **Policies**, **Administrative Templates**, **System**, and click **Kerberos**.
1. In the right pane, double-click **Kerberos client support for claims, compound authentication and Kerberos armoring**.
1. In the properties, click **Enabled** and click **OK**.
1. Close **Group Policy Management Editor**.

## PowerShell

1. Run **Terminal** as Administrator.
1. Configure the policy setting.

    ````powershell
    $name = '' # Between the quotes insert the name of the group policy object
    $key = `
        'HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\Kerberos\Parameters'

    Get-GPO -Name $name |
    Set-GPRegistryValue `
        -Key $key -ValueName 'EnableCbacAndArmor' -Type DWord -Value 1
    ````

## References

[Set-GPRegistryValue](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/set-gpregistryvalue)
