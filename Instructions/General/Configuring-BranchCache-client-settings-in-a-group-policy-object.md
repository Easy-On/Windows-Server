# Configuring BranchCache client settings in a group policy object

*Important:* This task is available in Group Policy Management only.

## Group Policy Management

1. Open **Group Policy Management**.
1. In Group Policy Management, expand **Forest: \<Forest name\>**, **Domains**, **\<Domain name\>**, and click **Group Policy Objects**.
1. In the context menu of the group policy object, click **Edit**.
1. In Group Policy Management Editor, expand **Computer Configuration**, **Policies**, **Administrative Templates**, **Network**, and click **BranchCache**.
1. Configure the settings for the BranchCache mode.

    * Hosted cache mode:

        1. Double-click **Turn on BranchCache**, click **Enabled**, and click **OK**.
        1. Double-click **Enable Automatic Hosted Cache Discovery by Service Connection Point**, click **Enabled**, and click **OK**.
        1. Double-click **Configure BranchCache for network files**, click **Enabled**, in **Type the maximum round trip network latency (milliseconds) after which caching begins**, type the latency, and click **OK**.

    * Distributed cache mode:

        1. Double-click **Enable Automatic Hosted Cache Discovery by Service Connection Point**, click **Not Configured**, and click **OK**.
        1. Double-click **Set BranchCache Distributed Cache Mode**, click **Enabled**, and click **OK**.

1. Under **Computer Configuration**, expand **Policies**, **Windows Settings**, **Security Settings**, **Windows Defender Firewall with Advanced Security**, **Windows Defender Firewall with Advanced Security**, and click **Inbound Rules** or **Outbound Rules**.
1. In the context menu of the rule type, click **New Rule...**
1. In New Rule Wizard, in step Rule Type, click **Predefined**, select the predefined rule, and click **Next >**.

    * Hosted cache mode: outbound rule **BranchCache - Hosted Cache Client (Uses HTTPS)**
    * Distributed cache mode: inbound and outbound rules **BranchCache - Content Retrieval (Uses HTTP)** and **BranchCache - Peer Discovery (Uses WSD)**

1. In step Predefined Rules, click **Next >**.
1. In step Action, click **Allow the connection** and click **Finish**.

    Repeat the last 4 steps for every rule.

1. Close **Group Policy Management Editor**.

## References

[Configure BranchCache for Network Files client computers](https://learn.microsoft.com/en-us/windows-server/networking/branchcache/deploy/configure-client-computers)
