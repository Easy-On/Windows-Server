# Configuring auditing on a folder

*Important:* Auditing events are only written if the audit policy **Audit object access** (or the subcategory **Audit File System**) is enabled on the computer.

## Desktop experience

1. Open **File Explorer**.
1. In File Explorer, navigate to the folder, for example **\\\\\<Server name\>\\\<Share name\>**.
1. In the context menu of the folder, click **Properties**.
1. In the folder properties, click the tab **Security**.
1. On the tab Security, click **Advanced**.
1. In Advanced Security Settings, click the tab **Auditing**.
1. On the tab Auditing, click **Add**.
1. In Auditing Entry, click the link **Select a principal**.
1. In Select User, Computer, Service Account, or Group, under **Enter the object name to select**, type the name of the user or group and click **OK**.
1. In Auditing Entry, in **Type**, select **Success**, **Fail**, or **All**.
1. In **Applies to**, select the scope, for example **This folder, subfolders and files**.
1. Under **Basic permissions**, activate the permissions to audit and click **OK**.
1. In Advanced Security Settings, click **OK**.
1. In the folder properties, click **OK**.

## PowerShell

1. Open **Terminal**.
1. Add the audit rule.

    ````powershell
    $computerName = '' # Between the quotes insert the name of the file server
    $path = '' # Between the quotes insert the local path of the folder
    $identity = '' # Between the quotes insert the name of the user or group
    $rights = 'ReadAndExecute' # File system rights to audit
    $auditFlags = 'Success' # Success, Failure, or both separated by comma

    Invoke-Command -ComputerName $computerName -ScriptBlock {
        $acl = Get-Acl -Path $using:path -Audit
        $auditRule = New-Object `
            -TypeName System.Security.AccessControl.FileSystemAuditRule `
            -ArgumentList `
                $using:identity, `
                $using:rights, `
                'ContainerInherit, ObjectInherit', `
                'None', `
                $using:auditFlags
        $acl.AddAuditRule($auditRule)
        $acl | Set-Acl -Path $using:path
    }
    ````

## References

[Apply a basic audit policy on a file or folder](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/apply-a-basic-audit-policy-on-a-file-or-folder)
