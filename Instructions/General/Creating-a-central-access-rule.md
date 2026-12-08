# Creating a central access rule

*Important:* A central access rule can be created using the graphical user interface only.

## Desktop experience

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, click **Dynamic Access Control**.
1. In Dynamic Access Control, double-click **Central Access Rules**.
1. In the **Tasks** pane, click **New**, **Central Access Rule**.
1. In Create Central Access Rule, under **General**, in **Name**, type the name of the rule.
1. Under **Target Resources**, click **Edit...**
1. In Central Access Rule, click **Add a condition**. In the drop-downs of the new row, from left to right, select the entries, for example **Resource**, the resource property, the operator, **Value**, and the value. Click **OK**.
1. Under **Permissions**, click **Use following permissions as current permissions** and click **Edit...**
1. In Advanced Security Settings for Permissions, click **Add**.
1. In Permission Entry, click **Select a principal**, type the name of the user or group, and click **OK**.
1. Under **Basic permissions**, activate the permissions.
1. Click **Add a condition**. In the drop-downs of the new row, from left to right, select the entries, for example **User**, the claim type, the operator, **Value**, and the value.
1. Click **OK**.
1. In Advanced Security Settings for Permissions, click **OK**.
1. In Create Central Access Rule, click **OK**.

## References

[Central Access Policy Scenario](https://learn.microsoft.com/en-us/windows-server/identity/solution-guides/dynamic-access-control--scenario-1--overview)
