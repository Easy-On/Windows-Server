# Setting attributes of Active Directory objects

## Desktop experience

1. Open **Active Directory Administrative Center**.
1. In Active Directory Administrative Center, find the object, for example by clicking the domain and double-clicking the container or by using **Global Search**.
1. Double-click the object.
1. For common user attributes, such as **Job title**, click the section **Organization** and type the value.
1. For other attributes, click the section **Extensions**, click the tab **Attribute Editor**, click the attribute, click **Edit**, type the value in **Value**, and click **OK**.
1. In the properties of the object, click **OK**.

## PowerShell

1. Open **Terminal**.
1. Set the attribute.

    ````powershell
    $identity = '' # Between the quotes insert the name of the user or computer
    $attribute = '' # Between the quotes insert the LDAP name of the attribute, e.g. department
    $value = '' # Between the quotes insert the value

    # For a user, use Set-ADUser instead of Set-ADComputer
    Set-ADComputer -Identity $identity -Replace @{ $attribute = $value }
    ````

    *Note:* For users, the parameter **-Title** sets the job title.

## References

[Set-ADComputer](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adcomputer)

[Set-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-aduser)
