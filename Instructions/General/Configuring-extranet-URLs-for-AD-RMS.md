# Configuring extranet URLs for AD RMS

*Important:* Configure the extranet URLs at the time of installation, even if they are not deployed initially. If external access is enabled after documents are protected, you must remove the protection first.

## Desktop experience

1. Sign in to an AD RMS server as an AD RMS administrator.
1. Open **Active Directory Rights Management Services**.
1. In Active Directory Rights Management Services, in the context menu of the server, click **Properties**.
1. In the properties, click the tab **Cluster URLs**.
1. On the tab Cluster URLs, activate **Extranet URLs**.
1. Beside **Licensing**, in the drop-down, click **https://** and, in the text field, type the extranet FQDN.
1. Beside **Certification**, in the drop-down, click **https://** and, in the text field, type the extranet FQDN.
1. Click **OK**.

## PowerShell

1. Sign in to an AD RMS server as an AD RMS administrator and run **Windows PowerShell** as Administrator.
1. Configure the extranet URLs.

    ````powershell
    $server = '' # Between the quotes insert the URL of the AD RMS server, e.g. https://vn2-srv1
    $fqdn = '' # Between the quotes insert the extranet FQDN

    Import-Module AdRmsAdmin
    New-PSDrive -PSProvider AdRmsAdmin -Name RMS -Root $server

    Set-ItemProperty `
        -Path RMS:\ `
        -Name ExtranetCertificationUrl `
        -Value "https://$fqdn/_wmcs/certification/certification.asmx"
    Set-ItemProperty `
        -Path RMS:\ `
        -Name ExtranetLicensingUrl `
        -Value "https://$fqdn/_wmcs/licensing"
    ````

## References

[AD RMS Cluster URLs](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/cc771271(v=ws.11))
