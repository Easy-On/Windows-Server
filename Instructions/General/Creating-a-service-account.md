# Creating a service account

## Desktop experience

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, click the domain in the navigation pane.
1. In the middle pane, double-click the organizational unit for service accounts.
1. In the context menu of an empty space in the middle pane, click **New**, **User**.
1. In Create User, in **Full name**, type the name of the service account.
1. In **User UPN logon**, type the logon name.
1. In **Password** and **Confirm password**, type a secure password.
1. Click **Other password options** and activate **Password never expires**.
1. Click **OK**.

## PowerShell

1. Open **Terminal**.
1. Create the service account.

    ````powershell
    $path = '' # Between the quotes insert the distinguished name of the organizational unit
    $name = '' # Between the quotes insert the full name of the account
    $samAccountName = '' # Between the quotes insert the logon name
    $userPrincipalName = '' # Between the quotes insert the UPN

    $user = New-ADUser `
        -Path $path `
        -Name $name `
        -UserPrincipalName $userPrincipalName `
        -SamAccountName $samAccountName `
        -PasswordNeverExpires $true `
        -PassThru
    ````

1. Set the password and enable the account.

    ````powershell
    $user | Set-ADAccountPassword -Reset
    $user | Set-ADUser -ChangePasswordAtLogon $false
    $user | Enable-ADAccount
    ````

    When prompted, enter a secure password in **Password** and **Repeat Password**.

## References

[New-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser)
