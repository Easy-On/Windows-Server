# Moving computers to an organizational unit

## Desktop experience

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, click the domain in the navigation pane.
1. In the middle pane, double-click the container or organizational unit that contains the computer, for example **Computers**.
1. In the context menu of the computer, click **Move...**
1. In Move, navigate to the target organizational unit, click it, and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Move the computer.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the computer
    <#
        Between the quotes insert the distinguished name of the target
        organizational unit
    #>
    $targetPath = ''
    Get-ADComputer -Identity $computerName |
    Move-ADObject -TargetPath $targetPath
    ````

## References

[Move-ADObject](https://learn.microsoft.com/en-us/powershell/module/activedirectory/move-adobject)
