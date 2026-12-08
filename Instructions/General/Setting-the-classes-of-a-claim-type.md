# Setting the classes of a claim type

## Desktop experience

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, click **Dynamic Access Control**.
1. In Dynamic Access Control, double-click **Claim Types**.
1. In Claim Types, double-click the claim type.
1. Under **Claims of this type can be issued to the following classes**, activate or deactivate **User** and **Computer** and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Set the classes.

    ````powershell
    $identity = '' # Between the quotes insert the display name of the claim type
    Get-ADClaimType -Identity $identity |
    Set-ADClaimType -AppliesToClasses User, Computer
    ````

## References

[Set-ADClaimType](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adclaimtype)
