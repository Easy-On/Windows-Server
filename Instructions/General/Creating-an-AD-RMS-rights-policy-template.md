# Creating an AD RMS rights policy template

## Desktop experience

1. Open **Active Directory Rights Management Services** on an AD RMS server.
1. In Active Directory Rights Management Services, expand the server and click **Rights Policy Templates**.
1. In Distributed Rights Policy Templates, click **Create distributed rights policy template**.
1. In Create Distributed Rights Policy Template, on page **Add Template Identification Information**, click **Add**.
1. In Add New Template Identification Information, in **Language**, select the language. In **Name**, type the name. In **Description**, type the description. Click **Add**.
1. On page Add Template Identification Information, click **Next >**.
1. On page **Add User Rights**, click **Add**.
1. In Add User or Group, click **Browse...**, type the name of the group, and click **OK** twice.
1. On page Add User Rights, activate the checkboxes of the rights.
1. Click **Next >**.
1. On page **Specify Expiration Policy**, activate **Use license expiration**, type the number of days, and click **Next >**.
1. On page **Specify Extended Policy**, click **Next >**.
1. On page **Specify Revocation Policy**, click **Finish**.

## PowerShell

1. On an AD RMS server, run **Windows PowerShell** as Administrator.
1. Create the template.

    ````powershell
    $server = '' # Between the quotes insert the URL of the AD RMS server, e.g. https://vn2-srv1
    $displayName = '' # Between the quotes insert the name of the template
    $description = '' # Between the quotes insert the description
    $userGroup = '' # Between the quotes insert the e-mail address of the group
    $right = @() # Between the parentheses insert the quoted rights, e.g. 'Edit', 'Reply', 'ReplyAll'
    $days = 7 # Insert the number of days until the use license expires

    Import-Module AdRmsAdmin
    New-PSDrive -PSProvider AdRmsAdmin -Name RMS -Root $server

    New-Item `
        -Path RMS:\RightsPolicyTemplate\ `
        -LocaleName 'en-us' `
        -DisplayName $displayName `
        -Description $description `
        -UserGroup $userGroup `
        -Right $right `
        -UseLicenseExpiredInDays $days
    ````

## References

[Rights Policy Templates](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/cc730741(v=ws.11))
