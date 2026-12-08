# Creating quota templates

## Desktop experience

1. Open **File Server Resource Manager**.
1. If File Server Resource Manager is not connected to the file server, connect it to the file server.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. In File Server Resource Manager, in the left pane, expand **Quota Management** and click **Quota Templates**.
1. In the context menu of **Quota Templates**, click **Create Quota Template...**
1. To copy the settings from an existing template, in **Copy properties from quota template**, click the template and click **Copy**.
1. In Create Quota Template, in **Template name**, type the name of the template.
1. In **Limit**, type the size and select the unit.
1. Select **Hard quota. Do not allow users to exceed limit** or **Soft quota. Allow users to exceed limit (use for monitoring)**.
1. Under **Notification thresholds**, click **Add...**
1. In Add Threshold, in **Generate notifications when usage reaches (%)**, type the percentage.
1. On the tab E-mail Message, activate **Send e-mail to the following administrators** and **Send e-mail to the user who exceeded the threshold** as required.
1. On the tab Event Log, activate **Send warning to event log**.
1. If the threshold must run a command, click the tab **Command**, activate **Run this command or script**, and type the command and its arguments.
1. In Add Threshold, click **OK**.

    Repeat the last 5 steps for every threshold.

1. In Create Quota Template, click **OK**.

## PowerShell

1. Open **Terminal**.
1. Connect to the file server using a remote PowerShell session.

    [Connecting File Server Resource Manager to a server](./Connecting-File-Server-Resource-Manager-to-a-server.md)

1. Create the actions for the thresholds.

    ````powershell
    $subject = '[Quota Threshold]% quota threshold exceeded'
    $body = @"
    User [Source Io Owner] has exceeded the [Quota Threshold]% quota threshold for quota on [Quota Path] on server [Server].
    The quota limit is [Quota Limit MB] MB and the current usage is [Quota Used MB] MB ([Quota Used Percent]% of limit).
    "@

    $action = @(
        (
            New-FsrmAction `
                -Type Email `
                -MailTo '[Source Io Owner Email]' `
                -Subject $subject `
                -Body $body
        )
        (New-FsrmAction -Type Event -EventType Warning -Body $body)
    )
    ````

    *Note:* In **-MailTo**, use **[Admin Email]** for administrators. Separate multiple recipients by commas. To run a command, use **New-FsrmAction -Type Command**.

1. Create the thresholds and the quota template.

    ````powershell
    $name = '' # Between the quotes insert the name of the quota template
    $size = 75MB # Insert the size of the quota
    $percentage = 85 # Insert the percentage of the threshold

    $threshold = @(
        New-FsrmQuotaThreshold -Percentage $percentage -Action $action
    )
    New-FsrmQuotaTemplate -Name $name -Size $size -Threshold $threshold
    ````

    *Note:* Add more thresholds to the array, separated by commas. To create a soft quota, add the parameter **-SoftLimit**.

    To base a quota template on an existing template, read the thresholds from **(Get-FsrmQuotaTemplate -Name \<Template name\>).Threshold**.

## References

[Create a Quota Template](https://learn.microsoft.com/en-us/windows-server/storage/fsrm/create-quota-template)

[New-FsrmQuotaTemplate](https://learn.microsoft.com/en-us/powershell/module/fileserverresourcemanager/new-fsrmquotatemplate)
