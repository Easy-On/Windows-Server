# Updating group policy on remote computers

## Desktop experience

*Note:* Group Policy Management can update only computers in an organizational unit. For computers in the default container **Computers**, use PowerShell.

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and navigate to the organizational unit that contains the computers.
1. In the context menu of the organizational unit, click **Group Policy Update...**
1. In Force Group Policy update, verify the number of affected computers and click **Yes**.
1. In Remote Group Policy update results, verify that the update on each computer **Succeeded** and click **Close**.

## PowerShell

1. Open **Terminal**.
1. Update the group policy.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the computer
    Invoke-GPUpdate -Computer $computerName -Force
    ````

## References

[Invoke-GPUpdate](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/invoke-gpupdate)
