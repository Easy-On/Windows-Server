# Creating a group policy object

## Desktop experience

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and click **Group Policy Objects**.
1. In the context menu of **Group Policy Objects**, click **New**.
1. In New GPO, in **Name**, type the name of the group policy object and click **OK**.

## PowerShell

1. Open **Terminal**.
1. Create the group policy object.

    ````powershell
    $name = '' # Between the quotes insert the name of the group policy object
    New-GPO -Name $name
    ````

## References

[New-GPO](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/new-gpo)
