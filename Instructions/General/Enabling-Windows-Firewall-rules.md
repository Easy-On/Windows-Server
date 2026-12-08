# Enabling Windows Firewall rules

## Windows Admin Center

1. Navigate to **Windows Admin Center**.
1. If necessary, add the server to Windows Admin Center.

    [Adding servers to Windows Admin Center](./Adding-servers-to-Windows-Admin-Center.md)

1. In Windows Admin Center, click the server.
1. In the server page, under **Tools**, click **Firewall**.
1. In Firewall, click the tab **Incoming rules**.
1. On the tab Incoming rules, click the rule to enable and click **Enable**.

    Repeat this step for every rule to enable.

## PowerShell

1. Open **Terminal**.
1. Enable the firewall rules by their display names.

    ````powershell
    $computerName = '' # Between the quotes, insert the server name
    $displayName = @(
        # Insert the display names of the rules, one per line, e.g.
        # 'File and Printer Sharing (SMB-In)'
    )

    Invoke-Command -ComputerName $computerName -ScriptBlock {
        Enable-NetFirewallRule -DisplayName $using:displayName
    }
    ````

## References

[Enable-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/enable-netfirewallrule)

[Manage Servers with Windows Admin Center](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/use/manage-servers)
