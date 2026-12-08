# Limiting the bandwidth of a virtual machine network adapter

## Desktop experience

1. On the Hyper-V host, open **Hyper-V Manager**.
1. In Hyper-V Manager, in the context menu of the virtual machine, click **Settings...**
1. In Settings, under **Hardware**, expand the network adapter and click **Advanced Features**.
1. Under Bandwidth Management, activate **Enable bandwidth management**.
1. In **Maximum bandwidth**, type the limit in Mbps and click **OK**.

    To remove the limit, deactivate **Enable bandwidth management** and click **OK**.

## PowerShell

1. On the Hyper-V host, run **Windows PowerShell** as Administrator.
1. Set the maximum bandwidth.

    ````powershell
    $vmName = '' # Between the quotes insert the name of the virtual machine
    $switchName = '' # Between the quotes insert the name of the virtual switch
    $maximumBandwidth = 8MB # Insert 0 to remove the limit

    Get-VMNetworkAdapter -VMName $vmName |
    Where-Object { $PSItem.SwitchName -eq $switchName } |
    Set-VMNetworkAdapter -MaximumBandwidth $maximumBandwidth
    ````

    *Note:* In PowerShell, the value is in bits per second. **8MB** is 8,388,608 bits per second.

## References

[Set-VMNetworkAdapter](https://learn.microsoft.com/en-us/powershell/module/hyper-v/set-vmnetworkadapter)
