# Lab: BranchCache

## Required VMs

* VN1-SRV1
* VN1-SRV4
* VN1-SRV10
* VN3-SRV1
* CL1
* CL3
* CL4

## Setup

1. On the host, run **Windows PowerShell** as Administrator.
1. In Windows PowerShell, connect WIN-CL3, and WIN-CL4 to VNet3.

    ````powershell
    C:\Labs\WS2025\LabResources\Move-VMtoVNet.ps1 `
        -VMName WIN-CL3 -SwitchName VNet2 -NewSwitchName VNet3 -SubnetValue 3
    C:\Labs\WS2025\LabResources\Move-VMtoVNet.ps1 `
        -VMName WIN-CL4 -SwitchName VNet1 -NewSwitchName VNet3 -SubnetValue 3
    ````

1. At the prompt Enter the password of the local Administrator account of WIN-CL*, enter the local Administrator password of CL*.
1. Join CL3 and CL4 to the domain.

    ````powershell
    C:\Labs\WS2025\LabResources\Add-VMToDomain.ps1 -VMName WIN-CL3
    C:\Labs\WS2025\LabResources\Add-VMToDomain.ps1 -VMName WIN-CL4
    ````

1. At the prompt Enter the password of the local Administrator account of WIN-CL*, enter the local Administrator password of CL*.
1. At the prompt Enter credentials of an account with permissions to join the computer to domain ad.adatum.com, enter the credentials of **Administrator@ad.adatum.com**.
1. Limit the bandwidth of the network adapter of **WIN-VN1-SRV10** connected to **VNet1** to 8 MB (about 8 Mbps).

    [Limiting the bandwidth of a virtual machine network adapter](../General/Limiting-the-bandwidth-of-a-virtual-machine-network-adapter.md)

1. On **CL1**, sign in as **ad\Administrator**.
1. On **CL3**, sign in as **ad\Administrator**.
1. On **CL4**, sign in as **ad\Administrator**.

## Introduction

Adatum wants to improve the performance accessing the file server from VNet2 and VNet3 using BranchCache. Because on VNet2 several servers are installed, one of the servers should be configured in hosted cache mode. On VNet3 the distributed cache mode should be used and validated.

## Known Issues

[No effect can be discovered](https://github.com/EnterpriseTrainingCenter/WindowsServer/issues/201)

## Exercises

1. [Configuring the file server and Active Directory for BranchCache](#exercise-1-configuring-the-file-server-and-active-directory-for-branchcache)
1. [Configuring and validating centralized BranchCache](#exercise-2-configuring-and-validating-branchcache-in-hosted-cache-mode)
1. [Configuring and validating peer-to-peer BranchCache](#exercise-3-configuring-and-validating-branchcache-in-distributed-cache-mode)

## Exercise 1: Configuring the file server and Active Directory for BranchCache

1. [Validate a slow network connection to VN1-SRV10](#task-1-validate-a-slow-network-connection-to-vn1-srv10)
1. [Install the BranchCache service role](#task-2-install-the-branchcache-service-role) on VN1-SRV10
1. [Enable hash publication for BranchCache](#task-3-enable-hash-publication-for-branchcache)
1. [Enable BranchCache for shares](#task-4-enable-branchcache-for-shares) IT and Marketing on VN1-SRV10

### Task 1: Validate a slow network connection to VN1-SRV10

Perform this task on CL3.

1. Open **Terminal**.
1. Copy the content of the IT share to the Documents folder while measuring the duration of the command.

    ````powershell
    Measure-Command -Expression { 
        Copy-Item \\vn1-srv10\IT\ ~\Documents\ -Recurse -Force
    }
    ````

    The command will run for about a minute. Take a note of the time measured to complete the command.

### Task 2: Install the BranchCache service role

Perform this task on CL1.

1. On **VN1-SRV10**, install the role service **BranchCache for Network Files** (```FS-BranchCache```).

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

### Task 3: Enable hash publication for BranchCache

Perform this task on CL1.

1. In the domain **ad.adatum.com**, create the group policy object **Custom Computer BranchCache File Server** and link it to the domain.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. Open **Group Policy Management**.
1. In **Group Policy Management**, in the context-menu of **Custom Computer BranchCache File Server**, click **Edit...**
1. In Group Policy Management Editor, expand **Computer Configuration**, **Policies**, **Administrative Templates**, **Network**, and click **Lanman Server**.
1. In the right pane, double-click **Hash Publication for BranchCache**.
1. In Hash Publication for BranchCache, click **Enabled**. Under **Hash publication actions**, click **Allow hash publication only for shared folder on which BranchCache is enabled**. Click **OK**.
1. Close **Group Policy Management Editor**.
1. Update the group policy on **VN1-SRV10**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

### Task 4: Enable BranchCache for shares

Perform this task on CL1.

1. On **VN1-SRV10**, enable BranchCache for the shares **IT** and **Marketing**.

    [Enabling BranchCache for a share](../General/Enabling-BranchCache-for-a-share.md)

## Exercise 2: Configuring and validating BranchCache in hosted cache mode

1. [Install the BranchCache feature](#task-1-install-the-branchcache-feature) on VN3-SRV1
1. [Configure the hosted cache](#task-2-configure-the-hosted-cache) on VN3-SRV1
1. [Configure BranchCache for clients](#task-3-configure-branchcache-for-clients) on VNet2
1. [Prehash and export a BranchCache package](#task-4-prehash-and-export-a-branchcache-package) of share IT on VN1-SRV10
1. [Remove the bandwidth limit on virtual machine](#task-5-remove-the-bandwidth-limit-on-virtual-machine) WIN-VN1-SRV10
1. [Import the BranchCache package](#task-6-import-the-branchcache-package) on VN3-SRV1
1. [Set the bandwidth limit on virtual machine](#task-7-set-the-bandwidth-limit-on-virtual-machine) WIN-VN1-SRV10 to 8MB
1. [Validate BranchCache](#task-8-validate-branchcache) on CL3

### Task 1: Install the BranchCache feature

Perform this task on CL1.

1. On **VN3-SRV1**, install the feature **BranchCache** (```BranchCache```).

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

### Task 2: Configure the hosted cache

Perform this task on CL1.

1. Open **Terminal**.
1. Create a CIM session to **VN3-SRV1**.

    ````powershell
    $cimSession = New-CimSession -ComputerName VN3-SRV1
    ````

1. Configure VN3-SRV1 as a hosted cache server and register a service connection point in Active Directory for automatic hosted cache server discovery by client computers.

    ````powershell
    Enable-BCHostedServer -CimSession $cimSession -RegisterSCP
    ````

1. Verify the correct configuration of the hosted cache server.

    ````powershell
    Get-BCStatus -CimSession $cimSession
    ````

    Under **HostedCacheServerConfiguration**, **HostedCacheServerIsEnabled** and **HostedCacheScpRegistrationEnabled** should be **True**. Under **DataCache**, take a note of **CurrentActiveCacheSize**. This should be 0.

1. Remove the CIM session.

    ````powershell
    Remove-CimSession -CimSession $cimSession
    ````

### Task 3: Configure BranchCache for clients

Perform this task on CL1.

1. In the domain **ad.adatum.com**, create the group policy object **Custom Computer BranchCache Client** and link it to the domain.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. Open **Group Policy Management**.
1. In **Group Policy Management**, in the context-menu of **Custom Computer BranchCache Client**, click **Edit**.
1. In Group Policy Management Editor, expand **Computer Configuration**, **Policies**, **Administrative Templates**, **Network** and click **BranchCache**.
1. In the right pane, double-click **Turn on BranchCache**.
1. In Turn on BranchCache, click **Enabled** and click **OK**.
1. In **Group Policy Management Editor**, double-click **Enable Automatic Hosted Cache Discovery By Service Connection Point**.
1. In Enable Automatic Hosted Cache Discovery By Service Connection Point, click **Enabled** and click **OK**.
1. In **Group Policy Management Editor**, double-click **Configure BranchCache for network files**.
1. In Configure BranchCache for network files, click **Enabled**. Under **Type the maximum round trip network latency (milliseconds) after which caching begins**, type **0**. Click **OK**.
1. In **Group Policy Management Editor**, expand **Computer Configuration**, **Policies**, **Windows Settings**, **Security Settings**, **Windows Defender Firewall with Advanced Security**, **Windows Defender Firewall with Advanced Security**, and click **Outbound Rules**.
1. In the context-menu of **Outbound Rules**, cick **New Rule...**
1. In New Outbound Rule Wizard, in step Rule Type, click **Predefined**, **BranchCache - Hosted Cache Client (Uses HTTPS)**, and click **Next >**.
1. In step Predefined Rules, click **Next >**.
1. In step Action, click **Allow the connection** and click **Finish**.
1. Close **Group Policy Management Editor**.
1. Update the group policy on **CL3**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

### Task 4: Prehash and export a BranchCache package

Perform this task on CL1.

1. Open **Terminal**.
1. Create a CIM session to **VN1-SRV10**.

    ````powershell
    $cimSession = New-CimSession -ComputerName VN1-SRV10
    ````

1. On VN1-SRV10, generate hashes and stage data of **D:\Shares\IT**.

    ````powershell
    Publish-BCFileContent `
        -CimSession $cimSession -StageData -Path D:\Shares\IT -Recurse
    ````

1. Export a BranchCache package to **D:\Shares\BCCachePackage**.

    ````powershell
    Export-BCCachePackage -CimSession $cimSession -Destination D:\Shares\BCCachePackage
    ````

1. Remove the CIM session.

    ````powershell
    Remove-CimSession -CimSession $cimSession
    ````

### Task 5: Remove the bandwidth limit on virtual machine

Perform this task on the host.

1. On the virtual machine **WIN-VN1-SRV10**, remove the bandwidth limit on the network adapter connected to **VNet1**.

    [Limiting the bandwidth of a virtual machine network adapter](../General/Limiting-the-bandwidth-of-a-virtual-machine-network-adapter.md)

### Task 6: Import the BranchCache package

Perform this task on CL1.

1. Open **Terminal**.
1. Create a remote PowerShell session to VN3-SRV1.

    ````powershell
    $pSSession = New-PSSession -ComputerName VN3-SRV1
    ````

1. Copy the BranchCache package from VN1-SRV10 to VN3-SRV1.

    ````powershell
    Copy-Item `
        -Path '\\vn1-srv10\d$\Shares\BCCachePackage' `
        -ToSession $pSSession `
        -Destination c:\
    ````

1. Enter the remote PowerShell session.

    ````powershell
    Enter-PSSession -Session $pSSession
    ````

1. Import the BranchCache package.

    ````powershell
    Import-BCCachePackage -Path C:\BCCachePackage
    ````

1. Verify the status of the hosted cache server.

    ````powershell
    Get-BCStatus
    ````

    Under **DataCache**, take a note of **CurrentActiveCacheSize**. This should be about 68 MB.

1. Exit and remove the remote PowerShell session

    ````powershell
    Exit-PSSession
    Remove-PSSession $pSSession
    ````

### Task 7: Set the bandwidth limit on virtual machine

Perform this task on the host.

1. On the virtual machine **WIN-VN1-SRV10**, set the maximum bandwidth to 8 MB (about 8 Mbps) on the network adapter connected to **VNet1**.

    [Limiting the bandwidth of a virtual machine network adapter](../General/Limiting-the-bandwidth-of-a-virtual-machine-network-adapter.md)

### Task 8: Validate BranchCache

Perform this task on CL3.

1. Open **Terminal**.
1. Copy the content of the IT share to the Documents folder while measuring the duration of the command.

    ````powershell
    Measure-Command -Expression { 
        Copy-Item \\vn1-srv10\IT\ ~\Documents\ -Recurse -Force
    }
    ````

    > The command should complete within seconds.

## Exercise 3: Configuring and validating BranchCache in distributed cache mode

1. [Configure BranchCache for distributed cache mode](#task-1-configure-branchcache-for-distributed-cache-mode)
1. [Validate BranchCache](#task-2-validate-branchcache) on CL3
1. [Validate BranchCache](#task-3-validate-branchcache) on CL4

### Task 1: Configure BranchCache for distributed cache mode

Perform this task on CL1.

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Group Policy Management**, **Forest: ad.adatum.com**, **Domains**, **ad.adatum.com** and click **ad.adatum.com**.
1. In **Group Policy Management**, in the context-menu of **Custom Computer BranchCache Client**, click **Edit**.
1. In Group Policy Management Editor, expand **Computer Configuration**, **Policies**, **Administrative Templates**, **Network** and click **BranchCache**.
1. Double-click **Enable Automatic Hosted Cache Discovery by Service Connection Point**.
1. In Enable Automatic Hosted Cache Discovery by Service Connection Point, click **Not Configured** and click **OK**.
1. In **Group Policy Management Editor**, double-click **Set BranchCache Distributed Cache Mode**.
1. In Set BranchCache Distributed Cache Mode, click **Enabled** and click **OK**.
1. In **Group Policy Management Editor**, expand **Computer Configuration**, **Policies**, **Windows Settings**, **Security Settings**, **Windows Defender Firewall with Advanced Security**, **Windows Defender Firewall with Advanced Security**, and click **Inbound Rules**.
1. In the context-menu of **Inbound Rules**, click **New Rule...**
1. In New Inbound Rule Wizard, in step Rule Type, click **Predefined**, **BranchCache - Content Retrieval (Uses HTTP)**, and click **Next >**.
1. In step Predefined Rules, click **Next >**.
1. In step Action, ensure **Allow the connection** is selected and click **Finish**.
1. In **Group Policy Management Editor**, in the context-menu of **Inbound Rules**, click **New Rule...**
1. In New Inbound Rule Wizard, in step Rule Type, click **Predefined**, **BranchCache - Peer Discovery (Uses WSD)**, and click **Next >**.
1. In step Predefined Rules, click **Next >**.
1. In step Action, ensure **Allow the connection** is selected and click **Finish**.
1. In **Group Policy Management Editor**, click **Outbound Rules**.
1. In the context-menu of **Outbound  Rules**, click **New Rule...**
1. In New Outbound Rule Wizard, in step Rule Type, click **Predefined**, **BranchCache - Content Retrieval (Uses HTTP)**, and click **Next >**.
1. In step Predefined Rules, click **Next >**.
1. In step Action, click **Allow the connection** is selected and click **Finish**.
1. In **Group Policy Management Editor**, in the context-menu of **Outbound Rules**, click **New Rule...**
1. In New Outbound Rule Wizard, in step Rule Type, click **Predefined**, **BranchCache - Peer Discovery (Uses WSD)**, and click **Next >**.
1. In step Predefined Rules, click **Next >**.
1. In step Action, click **Allow the connection** and click **Finish**.
1. Close **Group Policy Management Editor**.

### Task 2: Validate BranchCache

Perform this task on CL3.

1. Open **Terminal**.
1. Update the group policies.

    ````powershell
    gpupdate.exe
    ````

1. Copy the content of the IT share to the Documents folder while measuring the duration of the command.

    ````powershell
    Copy-Item \\vn1-srv10\IT\ ~\Documents\ -Recurse -Force
    ````

1. Get the status of BranchCache.

    ````powershell
    Get-BCStatus
    ````

    Under **DataCache**, the **CurrentActiveCacheSize** should be around 60 MB.

### Task 3: Validate BranchCache

Perform this task on CL4.

1. Open **Terminal**.
1. Update the group policies.

    ````powershell
    gpupdate.exe
    ````

1. Copy the content of the IT share to the Documents folder while measuring the duration of the command.

    ````powershell
    Measure-Command -Expression { 
        Copy-Item \\vn1-srv10\IT\ ~\Documents\ -Recurse -Force
    }
    ````

1. Get the status of BranchCache.

    ````powershell
    Get-BCStatus
    ````

    Under **DataCache**, the **CurrentActiveCacheSize** should be around 60 MB.

## Cleanup

Perform the cleanup on the host.

1. On the virtual machine **WIN-VN1-SRV10**, remove the bandwidth limit on the network adapter connected to **VNet1**.

    [Limiting the bandwidth of a virtual machine network adapter](../General/Limiting-the-bandwidth-of-a-virtual-machine-network-adapter.md)
