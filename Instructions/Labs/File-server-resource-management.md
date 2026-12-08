# Lab: File server resource management

## Required VMs

* VN1-SRV1
* VN1-SRV10
* CL1
* CL2

## Setup

1. On **CL1**, sign in as **ad\\Administrator**.

1. Run **c:\\LabResources\\Solutions\\New-UsersShare.ps1**.

1. On **CL2**, sign in as **ad\Lara**.

## Introduction

On your file server, users save excessive amounts of data and inappropriate files. Therefore, you need quotas and file screens. Moreover, you have to classify confidential files and archive them after a year. Overall, you need reports about the activities on your file server.

## Exercises

1. [Manage quotas](#exercise-1-manage-quotas)
1. [Manage file screening](#exercise-2-manage-file-screening)
1. [Use folder management properties](#exercise-3-use-folder-management-properties)
1. [Manage classification](#exercise-4-manage-classification)
1. [Create storage reports](#exercise-5-create-storage-reports)
1. [Create a file management task](#exercise-6-create-a-file-management-task)

## Exercise 1: Manage quotas

1. On **CL1**, create the quota template **75 MB Limit** on **VN1-SRV10** with a hard limit of **75 MB**. Create the following notification thresholds. In all cases, log an event.

    | Threshold | Notification                          |
    |-----------|---------------------------------------|
    | 85 %      | E-mail to the user                    |
    | 95 %      | E-mail to the user                    |
    | 100 %     | E-mail to the user and administrators |

    [Creating quota templates](../General/Creating-quota-templates.md)

    *Note:* If you receive an error message when you create the threshold, restart VN1-SRV10 and try again.

1. On **CL1**, create the quota template **50 MB Limit with 25 MB Extension** on **VN1-SRV10** as a copy of the template **200 MB Limit with 50 MB Extension**. Set a hard limit of **50 MB**. In the threshold **Warning (100 %)**, replace the command argument so that the template **75 MB Limit** is applied when the limit is reached. The command arguments are:

    ````shell
    quota modify /path:[Quota Path] /sourcetemplate:"75 MB Limit"
    ````

    [Creating quota templates](../General/Creating-quota-templates.md)

1. On **CL1**, apply the quota template **75 MB Limit** to **D:\\Shares\\IT** on **VN1-SRV10**.

    [Applying quotas](../General/Applying-quotas.md)

1. On **CL1**, auto-apply the quota template **50 MB Limit with 25 MB Extension** to **D:\\Shares\\Users** on **VN1-SRV10**.

    [Applying quotas](../General/Applying-quotas.md)

    [Viewing quotas](../General/Viewing-quotas.md)

    > You should see an individual quota applied to each sub-folder of D:\\Shares\\Users.

1. On **CL1**, create a folder **User11** in **\\\\VN1-SRV10\\Users** and view the quotas on **VN1-SRV10**.

    [Creating folders](../General/Creating-folders.md)

    [Viewing quotas](../General/Viewing-quotas.md)

    > You should see the quota 50 MB Limit with 25 MB Extension applied to D:\\Shares\\Users\\User11.

1. On **CL1**, map the drive **U:** to **\\\\VN1-SRV10\\Users\\User1** and check its capacity in the properties of the drive.

    [Mapping a network drive](../General/Mapping-a-network-drive.md)

    > Which capacity does a network drive mapped to one of the folders in the share \\\\VN1-SRV10\\Users have? The capacity should be 50 MB.

1. On **CL1**, copy all folders from **\\\\VN1-SRV10\\it** to **U:**.

    [Copying files and folders](../General/Copying-files-and-folders.md)

    > You should receive an error message that there is not enough space on the disk.

1. On **CL1**, check the capacity of the drive **U:** again.

    > Which capacity does the network drive have, after the quota limit was exceeded? The capacity should be 75 MB now.

1. On **CL1**, retry to copy all folders from **\\\\VN1-SRV10\\it** to **U:**.

    [Copying files and folders](../General/Copying-files-and-folders.md)

    > The copy process should work now.

1. On **CL1**, copy **\\\\VN1-SRV10\\c$\\LabResources\\Sample Documents\\Travel Packages** to **\\\\VN1-SRV10\\IT**. Then, copy it to **U:**.

    [Copying files and folders](../General/Copying-files-and-folders.md)

    > What happens, if the quota limit on \\\\VN1-SRV10\\IT is exceeded? You should receive error messages that there is not enough space on the disk. Even if you repeat the copy command, the error message does not disappear.

1. On **CL1**, change the quota on **D:\\Shares\\Users\\User1** on **VN1-SRV10** to **100 MB** and retry to copy **Travel Packages** to **U:**.

    [Changing a quota](../General/Changing-a-quota.md)

    [Copying files and folders](../General/Copying-files-and-folders.md)

    > Is it possible to increase the quota limit of an individual path of an auto-applied quota? Yes, and the copy process should succeed now.

1. On **CL1**, delete the folder **\\\\VN1-SRV10\\IT\\Travel Packages** and remove the mapped network drive **U:**.

    [Deleting files and folders](../General/Deleting-files-and-folders.md)

    [Mapping a network drive](../General/Mapping-a-network-drive.md)

## Exercise 2: Manage file screening

1. On **CL1**, create a file screen on **D:\\** on **VN1-SRV10** with the template **Block Executable Files**. Create a file screen exception for the file group **Executable Files** on **D:\\Shares\\IT**.

    [Creating file screens](../General/Creating-file-screens.md)

1. On **CL1**, copy some ps1-files from **C:\\LabResources\\Solutions** to **\\\\VN1-SRV10\\Marketing**. Then, make a copy of any other file in **\\\\VN1-SRV10\\Marketing**.

    [Copying files and folders](../General/Copying-files-and-folders.md)

    > Can you copy ps1-files to the Marketing share? You will receive an Access denied error message. Copying any other file succeeds, which proves that permissions are not the problem.

1. On **CL1**, copy some ps1-files from **C:\\LabResources\\Solutions** to **\\\\VN1-SRV10\\IT**.

    [Copying files and folders](../General/Copying-files-and-folders.md)

    > Can you copy ps1-files to the IT share? The process should succeed.

## Exercise 3: Use folder management properties

1. On **CL1**, add the value **Setup Files** to the classification property **Folder Usage** (```FolderUsage_MS```) on **VN1-SRV10**.

    [Adding a value to a classification property](../General/Adding-a-value-to-a-classification-property.md)

1. On **CL1**, set the folder usage property on **VN1-SRV10** as follows.

    | Folder                | Folder Usage |
    |-----------------------|--------------|
    | D:\\Shares\\Users     | User Files   |
    | D:\\Shares\\Finance   | Group Files  |
    | D:\\Shares\\IT        | Group Files  |
    | D:\\Shares\\Marketing | Group Files  |

    [Setting folder management properties](../General/Setting-folder-management-properties.md)

1. On **CL1**, set the property **Access-Denied Assistance Message** (```AccessDeniedMessage_MS```) of **D:\\Shares\\Finance** on **VN1-SRV10** to **Access to finance data is restricted. Please contact the finance manager to gain access.**

    [Setting folder management properties](../General/Setting-folder-management-properties.md)

1. On **CL2**, in **File Explorer**, navigate to **\\\\VN1-SRV10** and open the folders **Marketing** and **Finance**.

    > You should see a custom error message for Marketing as in [figure 1] and for Finance as in [figure 2].

    ![Access denied message with a standard assistance message][figure 1]

    *Figure 1: Access denied message with a standard assistance message*

    ![Access denied message with a folder-specific assistance message][figure 2]

    *Figure 2: Access denied message with a folder-specific assistance message*

## Exercise 4: Manage classification

1. On **CL1**, create the local classification property **Confidentiality** on **VN1-SRV10** of the type **Single Choice** with the possible values **Confidential**, **PII**, and **Secret**.

    [Creating a local classification property](../General/Creating-a-local-classification-property.md)

1. On **CL1**, create the following classification rules on **VN1-SRV10**. The rules apply to the folder usage **Group Files** and **User Files**, assign the property **Confidentiality**, and use the classification method **Content Classifier**.

    | Rule name                                          | Confidentiality | Expression Type | Expression  |
    |----------------------------------------------------|-----------------|-----------------|-------------|
    | On payroll set confidentiality to PII              | PII             | String          | payroll     |
    | On vertraulich set confidentiality to confidential | Confidential    | String          | vertraulich |
    | On tax set confidentiality to secret               | Secret          | String          | tax         |

    [Creating classification rules](../General/Creating-classification-rules.md)

1. On **CL1**, run the classification on **VN1-SRV10**. You will verify the classification in the next exercise.

    [Running the classification](../General/Running-the-classification.md)

## Exercise 5: Create storage reports

1. On **CL1**, create the storage report task **All reports** on **VN1-SRV10** and run it. Include all default reports and the report **Files by Property** with the property **Confidentiality**. The scope is **Group Files** and **User Files**. Schedule the task for every Monday at **07:00** with a limit of 2 hours.

    [Scheduling a storage report task](../General/Scheduling-a-storage-report-task.md)

1. On **CL1**, in **File Explorer**, navigate to **\\\\VN1-SRV10\\IT\\StorageReports\\Interactive** and review each report.

    > Which files are confidential, secret, or contain PII?

    > Why does the file screen audit report not list anything? There are no violations of file screens.

    > What are the largest files?

## Exercise 6: Create a file management task

*Note:* In a real-world scenario, you would configure notifications. Because notifications would delay the expiration of the files, they are not used in this lab. However, you may want to review the settings for notifications.

1. On **CL1**, create the file management task **Expire files with confidentiality level after 365 days** on **VN1-SRV10**. Use the following settings.

    | Setting   | Value                                                                        |
    |-----------|------------------------------------------------------------------------------|
    | Scope     | **Group Files** and **User Files**                                           |
    | Action    | File expiration to **D:\\Archive**                                           |
    | Condition | Property **Confidentiality** exists and 365 days since the last modification |
    | Schedule  | Every Saturday at **07:00**                                                  |

    [Creating a file management task](../General/Creating-a-file-management-task.md)

1. On **CL1**, run the file management task **Expire files with confidentiality level after 365 days** on **VN1-SRV10**.

    [Running a file management task](../General/Running-a-file-management-task.md)

1. On **CL1**, in **File Explorer**, navigate to **\\\\VN1-SRV10\\IT\\StorageReports\\Interactive** and open the latest HTML file with a name starting with **FileManagement-Expire files with confidentiality level after 365 days**.

    > Which files expired?

[figure 1]: ../../images/Access-Denied-Assistance-Message.png
[figure 2]: ../../images/Access-Denied-Assistance-Message-folder.png
