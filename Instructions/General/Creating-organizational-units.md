# Creating organizational units

## Desktop experience

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, click the domain in the navigation pane.
1. In the context menu of the domain or of the parent organizational unit, click **New**, **Organizational Unit**.
1. In Create Organizational Unit, in **Name**, type the name of the organizational unit and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Create the organizational unit.

    ````powershell
    $name = '' # Between the quotes insert the name of the organizational unit
    <#
        Between the quotes insert the distinguished name of the domain or the
        parent organizational unit, e.g. dc=ad,dc=adatum,dc=com
    #>
    $path = ''
    $organizationalUnit = New-ADOrganizationalUnit `
        -Name $name `
        -Path $path `
        -PassThru
    ````

## References

[New-ADOrganizationalUnit](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adorganizationalunit)
