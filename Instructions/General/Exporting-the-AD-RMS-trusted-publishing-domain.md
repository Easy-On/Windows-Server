# Exporting the AD RMS trusted publishing domain

## Desktop experience

1. Open **Active Directory Rights Management Services** on an AD RMS server.
1. In Active Directory Rights Management Services, expand the server, **Trust Policies**, and click **Trusted Publishing Domain**.
1. In Trusted Publishing Domains, in the context menu of the licensor certificate, click **Export Trusted Publishing Domain...**
1. In Export Trusted Publishing Domain, click **Save As...**, type the path and file name, and click **Save**.
1. In **Password** and **Confirm Password**, enter a secure password.
1. Click **Finish**.

## PowerShell

1. On an AD RMS server, run **Windows PowerShell** as Administrator.
1. Export the trusted publishing domain.

    ````powershell
    $server = '' # Between the quotes insert the URL of the AD RMS server, e.g. https://vn2-srv1
    $displayName = '' # Between the quotes insert the name of the licensor certificate
    $savedFile = '' # Between the quotes insert the path of the XML file

    Import-Module AdRmsAdmin
    New-PSDrive -PSProvider AdRmsAdmin -Name RMS -Root $server

    $tpd = Get-ChildItem RMS:\TrustPolicy\TrustedPublishingDomain\ |
        Where-Object { $PSItem.DisplayName -eq $displayName }
    Export-RmsTPD `
        -Path "RMS:\TrustPolicy\TrustedPublishingDomain\$($tpd.Id)" `
        -SavedFile $savedFile
    ````

    At the prompts **Password** and **Please type in a confirmed password**, enter a secure password.

## References

[Export-RmsTPD](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/ee921594(v=ws.11))
