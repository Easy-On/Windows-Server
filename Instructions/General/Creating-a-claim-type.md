# Creating a claim type

## Desktop experience

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, click **Dynamic Access Control**.
1. In Dynamic Access Control, double-click **Claim Types**.
1. In Claim Types, in the context menu of the empty area, click **New**, **Claim Type**.
1. In Create Claim Type, under **Source Attribute**, click the attribute.
1. If the claim type must offer suggested values, under **Suggested Value**, click **The following values are suggested**, click **Add...**, type the value in **Value** and **Display name**, and click **OK**. Repeat this step for every value.
1. If the claim type must be issued to computers as well, under **Claims of this type can be issued to the following classes**, activate **Computer**.
1. In Create Claim Type, click **OK**.

## PowerShell

1. Open **Terminal**.
1. Create the claim type.

    ````powershell
    $displayName = '' # Between the quotes insert the display name of the claim type
    $attribute = '' # Between the quotes insert the name of the source attribute, e.g. Department

    $schemaNamingContext = (Get-ADRootDSE).schemaNamingContext
    New-ADClaimType `
        -DisplayName $displayName `
        -SourceAttribute "CN=$attribute,$schemaNamingContext" `
        -ProtectedFromAccidentalDeletion $true
    ````

    *Note:* To offer suggested values, add the parameter **-SuggestedValues** with objects of the type **Microsoft.ActiveDirectory.Management.ADSuggestedValueEntry**. To issue claims to computers, add the parameter **-AppliesToClasses User, Computer**.

## References

[Create a Claim Type](https://learn.microsoft.com/en-us/windows-server/identity/solution-guides/dynamic-access-control--scenario-1--overview)

[New-ADClaimType](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adclaimtype)
