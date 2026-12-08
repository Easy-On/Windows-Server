# Enabling a resource property

## Desktop experience

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, click **Dynamic Access Control**.
1. In Dynamic Access Control, double-click **Resource Properties**.
1. In Resource Properties, in the context menu of the resource property, click **Enable**.

## PowerShell

1. Open **Terminal**.
1. Enable the resource property.

    ````powershell
    $identity = '' # Between the quotes insert the name of the resource property, e.g. Confidentiality_MS
    Set-ADResourceProperty -Identity $identity -Enabled $true
    ````

## References

[Set-ADResourceProperty](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adresourceproperty)
