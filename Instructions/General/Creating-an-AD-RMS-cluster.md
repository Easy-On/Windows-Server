# Creating an AD RMS cluster

*Important:* The role service **Active Directory Rights Management Server** must be installed on the server, the web server certificate must be installed on the server, and the service account must exist.

## Desktop experience

1. Sign in to the first server of the cluster.
1. Open **Server Manager**.
1. In Server Manager, at the top-right, click *Notifications* (the flag icon with the yellow exclamation mark).
1. Under **Configuration required for Active Directory Rights Management Services**, click **Perform additional configuration.**
1. In AD RMS Configuration, on page **AD RMS**, click **Specify...**
1. In the dialog Type User Account Name and Password, enter the credentials of a domain administrator.
1. On page **AD RMS**, click **Next >**.
1. On page **AD RMS Cluster**, ensure **Create a new AD RMS root cluster** is selected and click **Next >**.
1. On page **Configuration Database**, ensure **Specify a database server and a database instance** is selected. Under **Server**, type the name of the database server and click **List**.
1. Select the instance in **Database Instance** and click **Next >**.
1. On page **Service Account**, click **Select...**
1. In **User name**, type the user principal name of the service account, type the **Password**, and click **OK**. Click **Next >**.
1. On page **Cryptographic Mode**, ensure **Cryptographic Mode 2 (RSA 2048-bit keys/SHA-256 hashes)** is selected and click **Next >**.
1. On page **Cluster Key Storage**, ensure **Use AD RMS centrally managed key storage** is selected and click **Next >**.
1. On page **Cluster Key Password**, type a long and secure password in **Password** and **Confirm Password**. Take a note of the password. Click **Next >**.
1. On page **Cluster Web Site**, click **Next >**.
1. On page **Cluster Address**, ensure **Use an SSL-encrypted connection (https://)** is selected. Under **Fully-Qualified Domain Name**, type the FQDN of the cluster and click **Next >**.
1. On page **Server certificate**, click the certificate issued to the cluster FQDN and click **Next >**.
1. On page **Licensor Certificate**, in **Name**, type the name of the licensor certificate and click **Next >**.
1. On page **SCP Registration**, ensure **Register the SCP now** is selected and click **Next >**.
1. On page **Confirmation**, click **Install**.
1. On page **Results**, click **Close**.

## PowerShell

1. On the first server of the cluster, run **Windows PowerShell** as Administrator.
1. Configure and install the cluster.

    ````powershell
    $databaseServer = '' # Between the quotes insert the FQDN of the database server
    $clusterUrl = '' # Between the quotes insert the cluster URL, e.g. https://rms.ad.adatum.com
    $slcName = '' # Between the quotes insert the name of the Server Licensor Certificate

    Import-Module ADRMS
    New-PSDrive -PSProvider ADRMSInstall -Name RC -Root RootCluster

    Set-ItemProperty -Path RC:\ClusterDatabase -Name ServerName -Value $databaseServer

    # Enter the credentials of the service account
    $serviceAccount = Get-Credential
    Set-ItemProperty -Path RC:\ -Name ServiceAccount -Value $serviceAccount

    Set-ItemProperty -Path RC:\CryptoSupport -Name SupportCryptoMode2 -Value $true
    Set-ItemProperty -Path RC:\ClusterKey -Name UseCentrallyManaged -Value $true

    # Enter a long and secure password and take a note of it
    $password = Read-Host -AsSecureString -Prompt 'Cluster Key Password'
    Set-ItemProperty `
        -Path RC:\ClusterKey -Name CentrallyManagedPassword -Value $password

    Set-ItemProperty -Path RC:\ClusterWebSite -Name WebSiteName -Value 'Default Web Site'
    Set-ItemProperty -Path RC:\ -Name ClusterURL -Value $clusterUrl

    # Use the longest lasting certificate for the cluster FQDN
    $subject = 'CN=' + ([Uri]$clusterUrl).Host
    $now = Get-Date
    $certificate = Get-ChildItem 'Cert:\LocalMachine\My' |
        Where-Object {
            $PSItem.Subject -eq $subject `
            -and $now -gt $PSItem.NotBefore `
            -and $now -lt $PSItem.NotAfter
        } |
        Sort-Object NotAfter -Descending |
        Select-Object -First 1

    Set-ItemProperty -Path RC:\SSLCertificateSupport -Name SSLCertificateOption -Value Existing
    Set-ItemProperty `
        -Path RC:\SSLCertificateSupport -Name Thumbprint -Value $certificate.Thumbprint

    Set-ItemProperty -Path RC:\ -Name SLCName -Value $slcName
    Set-ItemProperty -Path RC:\ -Name RegisterSCP -Value $true

    Install-ADRMS -Path RC:\ -Force
    ````

## References

[Using Windows PowerShell to Deploy AD RMS](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/ee921594(v=ws.11))
