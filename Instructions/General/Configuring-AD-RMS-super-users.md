# Configuring AD RMS super users

## Desktop experience

1. Open **Active Directory Rights Management Services** on an AD RMS server.
1. In Active Directory Rights Management Services, expand the server, **Security Policies**, and click **Super Users**.
1. To enable super users, in the context menu of **Super Users**, click **Enable Super Users**.
1. To change the super user group, in Super Users, click **Change super user group**, click **Browse...**, type the name of the group, and click **OK**. If **Multiple Names Found** appears, click the group and click **OK**. Click **OK**.
1. To disable super users, in the context menu of **Super Users**, click **Disable Super Users**.

## PowerShell

1. On an AD RMS server, run **Windows PowerShell** as Administrator.
1. Configure the super users.

    ````powershell
    $server = '' # Between the quotes insert the URL of the AD RMS server, e.g. https://vn2-srv1
    $isEnabled = $true # Insert $false to disable super users
    $superUserGroup = '' # Between the quotes insert the e-mail address of the super user group

    Import-Module AdRmsAdmin
    New-PSDrive -PSProvider AdRmsAdmin -Name RMS -Root $server

    $path = 'RMS:\SecurityPolicy\SuperUser'
    Set-ItemProperty -Path $path -Name 'IsEnabled' -Value $isEnabled
    Set-ItemProperty -Path $path -Name SuperUserGroup -Value $superUserGroup
    ````

## References

[Super Users](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/cc771229(v=ws.11))
