# Requesting a web server certificate

*Important:* The account that requests the certificate needs the permissions **Read** and **Enroll** on the certificate template **Web Server**.

## Desktop experience

1. Sign in to the server the certificate is for.
1. Run **gpupdate.exe**.
1. Run **certlm.msc**.
1. In certlm - [Certificates - Local Computer], expand **Personal** and click **Certificates**.
1. In the context menu of Certificates, click **All Tasks**, **Request New Certificate...**
1. In Certificate Enrollment, on page Before You Begin, click **Next**.
1. On page Select Certificate Enrollment Policy, ensure **Active Directory Enrollment Policy** is selected and click **Next**.
1. On page Request Certificates, activate the checkbox **Web Server** and click the link **More information is required to enroll for this certificate. Click here to configure settings.**
1. In Certificate Properties, under **Subject name**, in **Type**, click **Common name**. In **Value**, type the main DNS name and click the top **Add >**.
1. Under **Alternative name**, in **Type**, click **DNS**. In **Value**, type a DNS name and click the bottom **Add >**.

    Repeat this step for every DNS name.

1. Click **OK**.
1. On page Request Certificates, click **Enroll**.
1. On page Certificate Installation Results, click **Finish**.

## PowerShell

1. Sign in to the server the certificate is for and run **Windows PowerShell** as Administrator.
1. Update the group policies.

    ````powershell
    gpupdate.exe
    ````

1. Request the certificate.

    ````powershell
    $dnsName = @(
        # Between the quotes insert the DNS names, one per line. The first is the subject.
        ''
    )
    Get-Certificate `
        -Template WebServer `
        -SubjectName "cn=$($dnsName[0])" `
        -DnsName $dnsName `
        -CertStoreLocation 'Cert:\LocalMachine\My'
    ````

## References

[Get-Certificate](https://learn.microsoft.com/en-us/powershell/module/pki/get-certificate)
