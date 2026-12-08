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

1. On **CL3**, copy the content of **\\\\vn1-srv10\\IT** to the folder **Documents** of your profile and measure the duration of the copy.

    [Measuring the duration of a file copy](../General/Measuring-the-duration-of-a-file-copy.md)

    The command runs for about a minute. Take a note of the duration.

1. On **CL1**, install the role service **BranchCache for Network Files** (```FS-BranchCache```) on **VN1-SRV10**.

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

1. On **CL1**, create the group policy object **Custom Computer BranchCache File Server** and link it to the domain **ad.adatum.com**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. On **CL1**, in the group policy object **Custom Computer BranchCache File Server**, enable hash publication for BranchCache and allow it only for shared folders on which BranchCache is enabled.

    [Configuring BranchCache hash publication in a group policy object](../General/Configuring-BranchCache-hash-publication-in-a-group-policy-object.md)

1. On **CL1**, update the group policy on **VN1-SRV10**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

1. On **CL1**, enable BranchCache for the shares **IT** and **Marketing** on **VN1-SRV10**.

    [Enabling BranchCache for a share](../General/Enabling-BranchCache-for-a-share.md)

## Exercise 2: Configuring and validating BranchCache in hosted cache mode

1. On **CL1**, install the feature **BranchCache** (```BranchCache```) on **VN3-SRV1**.

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

1. On **CL1**, configure **VN3-SRV1** as hosted cache server and register a service connection point in Active Directory.

    [Configuring a BranchCache hosted cache server](../General/Configuring-a-BranchCache-hosted-cache-server.md)

    Take a note of **CurrentActiveCacheSize**. It should be 0.

1. On **CL1**, create the group policy object **Custom Computer BranchCache Client** and link it to the domain **ad.adatum.com**.

    [Creating a group policy object](../General/Creating-a-group-policy-object.md)

    [Linking a group policy object](../General/Linking-a-group-policy-object.md)

1. On **CL1**, in the group policy object **Custom Computer BranchCache Client**, configure BranchCache for clients in hosted cache mode with automatic hosted cache discovery by service connection point and a maximum round trip latency of **0** milliseconds.

    [Configuring BranchCache client settings in a group policy object](../General/Configuring-BranchCache-client-settings-in-a-group-policy-object.md)

1. On **CL1**, update the group policy on **CL3**.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

1. On **CL1**, generate the hashes and stage the data of **D:\\Shares\\IT** on **VN1-SRV10** and export a BranchCache package to **D:\\Shares\\BCCachePackage**.

    [Exporting a BranchCache package](../General/Exporting-a-BranchCache-package.md)

1. On the host, remove the bandwidth limit on the network adapter connected to **VNet1** of the virtual machine **WIN-VN1-SRV10**.

    [Limiting the bandwidth of a virtual machine network adapter](../General/Limiting-the-bandwidth-of-a-virtual-machine-network-adapter.md)

1. On **CL1**, copy the package **\\\\vn1-srv10\\d$\\Shares\\BCCachePackage** to **C:\\** on **VN3-SRV1** and import it.

    [Importing a BranchCache package](../General/Importing-a-BranchCache-package.md)

    Take a note of **CurrentActiveCacheSize**. It should be about 68 MB.

1. On the host, set the maximum bandwidth on the network adapter connected to **VNet1** of the virtual machine **WIN-VN1-SRV10** to 8 MB (about 8 Mbps).

    [Limiting the bandwidth of a virtual machine network adapter](../General/Limiting-the-bandwidth-of-a-virtual-machine-network-adapter.md)

1. On **CL3**, copy the content of **\\\\vn1-srv10\\IT** to the folder **Documents** of your profile and measure the duration of the copy.

    [Measuring the duration of a file copy](../General/Measuring-the-duration-of-a-file-copy.md)

    > The command should complete within seconds.

## Exercise 3: Configuring and validating BranchCache in distributed cache mode

1. On **CL1**, in the group policy object **Custom Computer BranchCache Client**, switch BranchCache to distributed cache mode.

    [Configuring BranchCache client settings in a group policy object](../General/Configuring-BranchCache-client-settings-in-a-group-policy-object.md)

1. On **CL3**, update the group policy, copy the content of **\\\\vn1-srv10\\IT** to the folder **Documents** of your profile, and view the BranchCache status.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

    [Measuring the duration of a file copy](../General/Measuring-the-duration-of-a-file-copy.md)

    [Viewing the BranchCache status](../General/Viewing-the-BranchCache-status.md)

    > Under DataCache, the CurrentActiveCacheSize should be around 60 MB.

1. On **CL4**, update the group policy, copy the content of **\\\\vn1-srv10\\IT** to the folder **Documents** of your profile while measuring the duration, and view the BranchCache status.

    [Updating group policy on remote computers](../General/Updating-group-policy-on-remote-computers.md)

    [Measuring the duration of a file copy](../General/Measuring-the-duration-of-a-file-copy.md)

    [Viewing the BranchCache status](../General/Viewing-the-BranchCache-status.md)

    > Under DataCache, the CurrentActiveCacheSize should be around 60 MB.

## Cleanup

1. On the host, remove the bandwidth limit on the network adapter connected to **VNet1** of the virtual machine **WIN-VN1-SRV10**.

    [Limiting the bandwidth of a virtual machine network adapter](../General/Limiting-the-bandwidth-of-a-virtual-machine-network-adapter.md)
