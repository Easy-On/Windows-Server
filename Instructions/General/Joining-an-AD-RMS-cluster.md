# Joining an AD RMS cluster

*Important:* The role service **Active Directory Rights Management Server** must be installed on the server, the web server certificate must be installed on the server, and the AD RMS cluster must exist. You need the cluster key password.

## Desktop experience

1. Sign in to the server that joins the cluster.
1. Open **Server Manager**.
1. In Server Manager, at the top-right, click *Notifications* (the flag icon with the yellow exclamation mark).
1. Under **Configuration required for Active Directory Rights Management Services**, click **Perform additional configuration.**
1. In AD RMS Configuration, on page **AD RMS**, click **Specify...**
1. In the dialog Type User Account Name and Password, enter the credentials of a domain administrator.
1. On page **AD RMS**, click **Next >**.
1. On page **AD RMS Cluster**, ensure **Join an existing AD RMS Cluster** is selected and click **Next >**.
1. On page **Configuration Database**, under **Server**, type the name of the database server and click **List**.
1. Select the instance in **Database Instance** and the configuration database in **Configuration Database Name**. Click **Next >**.
1. On page **Database Information**, in **Password** and **Confirm Password**, type the cluster key password and click **Next >**.
1. On page **Service Account**, click **Select...**
1. In **User name**, type the user principal name of the service account, type the **Password**, and click **OK**. Click **Next >**.
1. On page **Cluster Web Site**, click **Next >**.
1. On page **Confirmation**, click **Install**.
1. On page **Results**, click **Close**.

## PowerShell

1. On the server that joins the cluster, run **Windows PowerShell** as Administrator.
1. Join the cluster.

    ````powershell
    $databaseServer = '' # Between the quotes insert the FQDN of the database server
    $databaseName = '' # Between the quotes insert the name of the configuration database

    Import-Module ADRMS
    New-PSDrive -PSProvider ADRMSInstall -Name RC -Root JoinCluster

    # Enter the credentials of the service account
    $serviceAccount = Get-Credential
    Set-ItemProperty -Path RC:\ -Name ServiceAccount -Value $serviceAccount

    Set-ItemProperty -Path RC:\ClusterDatabase -Name ServerName -Value $databaseServer
    Set-ItemProperty -Path RC:\ClusterDatabase -Name DatabaseName -Value $databaseName

    # Enter the cluster key password
    $password = Read-Host -AsSecureString -Prompt 'Cluster Key Password'
    Set-ItemProperty `
        -Path RC:\ClusterKey -Name CentrallyManagedPassword -Value $password

    Install-ADRMS -Path RC:\ -Force
    ````

1. Bind the web server certificate to the **Default Web Site**.

    ````powershell
    $subject = '' # Between the quotes insert the subject, e.g. CN=rms.ad.adatum.com
    $now = Get-Date
    $certificate = Get-ChildItem 'Cert:\LocalMachine\My' |
        Where-Object {
            $PSItem.Subject -eq $subject `
            -and $now -gt $PSItem.NotBefore `
            -and $now -lt $PSItem.NotAfter
        } |
        Sort-Object NotAfter -Descending |
        Select-Object -First 1

    $binding = Get-WebBinding -Name 'Default Web Site' -Protocol https -Port 443
    $binding.AddSslCertificate($certificate.GetCertHashString(), 'my')
    ````

## References

[Using Windows PowerShell to Deploy AD RMS](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/ee921594(v=ws.11))
