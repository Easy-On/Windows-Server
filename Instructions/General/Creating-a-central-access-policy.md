# Creating a central access policy

## Desktop experience

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, click **Dynamic Access Control**.
1. In Dynamic Access Control, double-click **Central Access Policies**.
1. In the **Tasks** pane, click **New**, **Central Access Policy**.
1. In Create Central Access Policy, under **General**, in **Name**, type the name of the policy.
1. Under **Member Central Access Rules**, click **Add...**
1. In Add Central Access Rules, click the rules, click **>>**, and click **OK**.
1. In Create Central Access Policy, click **OK**.

## PowerShell

1. Open **Terminal**.
1. Create the policy and add the rules.

    ````powershell
    $name = '' # Between the quotes insert the name of the policy
    $rule = @() # Between the parentheses insert the quoted names of the central access rules

    New-ADCentralAccessPolicy -Name $name
    Add-ADCentralAccessPolicyMember -Identity $name -Members $rule
    ````

## References

[New-ADCentralAccessPolicy](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adcentralaccesspolicy)
