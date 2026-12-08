# Lab: File server resource management

## Required VMs

* VN1-SRV1
* VN1-SRV10
* CL1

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

1. [Create quota templates](#task-1-create-quota-templates). The first template should have a 75 MB hard limit. It should e-mail the user, when 85 and 95 % of the limit is reached, and e-mail the user and the administrators, when 100 % is reached. In all cases an event should be logged. The second template should be a copy of the 200 MB Limit with 50 MB Extension template. It should have a 50 MB hard limit and apply the 75 MB quota template, when 100 % is reached.
1. [Apply quotas](#task-2-apply-quotas). Apply the 75 MB Limit quota template to D:\\Shares\\IT. Auto-apply the 50 MB Limit with 25 MB Extension quota template to D:\\Shares\\Users.
1. [Verify the effect of quotas](#task-3-verify-the-effects-of-quotas)

    > Which capacity does a network drive mapped to one of the folders in the share \\\\VN1-SRV10\\Users?

    > Which capacity is does the network drive have, after the quota limit was exceeded?

    > What happens, if the quota limit on \\\\VN1-SRV10\\IT is exceeded?

    > Is it possible to increase the quota limit of an individual path of an auto-applied quota?

### Task 1: Create quota templates

Perform this task on CL1.

1. On **VN1-SRV10**, create the quota template **75 MB Limit** with the following settings.

    | Setting   | Value                                                       |
    |-----------|-------------------------------------------------------------|
    | Limit     | **75 MB**, hard quota                                       |
    | Threshold | **85 %**: e-mail to the user, event log                     |
    | Threshold | **95 %**: e-mail to the user, event log                     |
    | Threshold | **100 %**: e-mail to the user and administrators, event log |

    [Creating quota templates](../General/Creating-quota-templates.md)

    *Note:* If you receive an error message when creating the threshold, restart VN1-SRV10 and start the task again.

1. On **VN1-SRV10**, create the quota template **50 MB Limit with 25 MB Extension** as a copy of the template **200 MB Limit with 50 MB Extension**. Set the limit to **50 MB** (hard quota). In the threshold **Warning (100 %)**, change the command arguments to the following value, so that the template **75 MB Limit** is applied when the limit is reached.

    ````shell
    quota modify /path:[Quota Path] /sourcetemplate:"75 MB Limit"
    ````

    [Creating quota templates](../General/Creating-quota-templates.md)

### Task 2: Apply quotas

Perform this task on CL1.

1. On **VN1-SRV10**, apply the quota template **75 MB Limit** to **D:\\Shares\\IT**.

    [Applying quotas](../General/Applying-quotas.md)

1. On **VN1-SRV10**, auto-apply the quota template **50 MB Limit with 25 MB Extension** to **D:\\Shares\\Users**.

    [Applying quotas](../General/Applying-quotas.md)

    > You should see an individual quota applied to each sub-folder of D:\\Shares\\Users.

### Task 3: Verify the effects of quotas

Perform this task on CL1.

1. Open **File Explorer**, navigate to \\\\VN1-SRV10\\Users
1. In File Explorer, in \\\\VN1-SRV10\\Users create a new folder with the name **User11**.
1. Open **File Server Resource Manager**.
1. In File Server Resource Manager, in the left pane, in the context menu of **File Server Resource Manager**, click **Connect to Another Computer...**
1. In Connect to Another Computer, click **Another computer**, type **VN1-SRV10**, and click **OK**.
1. In the left pane, expand **Quota Management** and click **Quotas**.

    > You should see a the quota 50 MB Limit with 25 MB Extension applied to D:\\Shares\\Users\\User11.

1. Open **Terminal**.
1. Map a drive U to \\\\VN1-SRV10\\Users\\User1

    ````powershell
    New-PSDrive -Name U -PSProvider FileSystem -Root \\VN1-SRV10\Users\User1 -Persist
    ````

1. Switch to **File Explorer**.
1. In File Explorer, click **This PC**.
1. In This PC, in the context menu of **User1 (\\\\VN1-SRV10\\Users) (U:)**, click **Properties**. On tab **General**, note the Capacity.

    > The capacity should be 50 MB.

1. Close **User1 (\\\\VN1-SRV10\\Users) (U:) Properties**.
1. Copy all folders from **\\\\VN1-SRV10\\it** to **U:**. Use either File Explorer, or in **Terminal**, PowerShell.

    ````powershell
    Copy-Item \\VN1-SRV10\IT\* u:\ -Recurse
    ````

    > You should receive an error message, that not enough space is on the disk.

1. In This PC, in the context menu of **User1 (\\\\VN1-SRV10\\Users) (U:)**, click **Properties**. On tab **General**, note the Capacity.

    > The capacity should be 75 MB now.

1. Close **User1 (\\\\VN1-SRV10\\Users) (U:) Properties**.
1. Retry to copy all folders from **\\\\VN1-SRV10\\it** to **U:**. Use either File Explorer, or in **Terminal**, PowerShell.

    ````powershell
    Copy-Item \\VN1-SRV10\IT\* u:\ -Recurse -Force
    ````

    > The copy process should work now.

1. Copy **\\\\VN1-SRV10\\c$\\LabResources\\Sample Documents\\Travel Packages** to **\\\\VN1-SRV10\\IT**. Use either File Explorer, or in **Terminal**, PowerShell.

    ````powershell
    Copy-Item `
        -Path '\\VN1-SRV10\c$\LabResources\Sample Documents\Travel Packages\' `
        -Destination \\VN1-SRV10\IT\ `
        -Recurse `
        -Force
    ````

    > You should receive error messages, that not enough space is on the disk. Even if you try to repeat the copy command, the error message will not disappear.

1. Copy **\\\\VN1-SRV10\\c$\\LabResources\\Sample Documents\\Travel Packages** to **U:**. Use either File Explorer, or in **Terminal**, PowerShell.

    ````powershell
    Copy-Item `
        -Path '\\VN1-SRV10\c$\LabResources\Sample Documents\Travel Packages\' `
        -Destination U:\ `
        -Recurse `
        -Force
    ````

    > You should receive error messages, that not enough space is on the disk. Even if you try to repeat the copy command, the error message will not disappear.

1. Switch to **File Server Resource Manager**.
1. In **Quotas**, double-click the quota on **D:\\Shares\\Users\\User1**.
1. In Quota Properties of D:\\Shares\\Users\\User1, under **Limit**, type **100** and click **OK**.

    Alternatively you could use the following PowerShell commands in **Terminal**:

    ````powershell
    Enter-PSSession VN1-SRV10
    Set-FSRMQuota -Path D:\Shares\Users\User1\ -Size 100MB
    Exit-PSSesseion
    ````

1. Retry to copy **\\\\VN1-SRV10\\c$\\LabResources\\Sample Documents\\Travel Packages** to **U:**. Use either File Explorer, or in **Terminal**, PowerShell.

    ````powershell
    Copy-Item `
        -Path '\\VN1-SRV10\c$\LabResources\Sample Documents\Travel Packages\' `
        -Destination U:\ `
        -Recurse `
        -Force
    ````

    > The copy process should succeed now.

1. Delete the folder **\\\\VN1-SRV10\\IT\\Travel Packages**.

    ````powershell
    Remove-Item '\\VN1-SRV10\IT\Travel Packages' -Recurse

1. Switch to **Terminal** and remove the mapped network drive.

    ````powershell
    Remove-PSDrive -Name U
    ````

## Exercise 2: Manage file screening

1. [Create a file screen](#task-1-create-a-file-screen) blocking all executables on D:\, but allow them on D:\Shares\IT.
1. [Verify the effect of file screens](#task-2-verify-the-effect-of-file-screens)

    > Can you copy ps1-files to the Marketing share?

    > Can you copy ps1-files to the IT share?

### Task 1: Create a file screen

Perform this task on CL1.

1. On **VN1-SRV10**, create a file screen on **D:\\** with the template **Block Executable Files**. Create a file screen exception for the file group **Executable Files** on **D:\\Shares\\IT**.

    [Creating file screens](../General/Creating-file-screens.md)

### Task 2: Verify the effect of file screens

Perform this task on CL1.

1. Copy some ps1-files from **C:\\LabResources\\Solutions** to **\\\\VN1-SRV10\\Marketing**.

    > You will receive an 'Access denied' error message.

1. In **\\\\VN1-SRV10\\Marketing** try to make a copy of any other file.

    > The process should succeed, which proves, that permissions are not the problem.

1. Copy some ps1-files from **C:\\LabResources\\Solutions** to **\\\\VN1-SRV10\\IT**.

    > The process should succeed.

## Exercise 3: Use folder management properties

1. [Add a value to the Folder Usage property](#task-1-add-a-value-to-the-folder-usage-property) called Setup files
1. [Set the Folder Usage property](#task-2-set-the-folder-usage-property) of D:\Shares\Users to User Files, and of all other folders in D:\Shares to Group Files.
1. [Create an Access Denied Assistance Message](#task-3-create-an-access-denied-assistance-message-for-a-folder) for a folder. Access denied for D:\Shares\Finance should generate the following text:

    Access to finance data is restricted. Please contact the finance manager to gain access.

1. [Verify the user-friendly access denied messages](#task-4-verify-the-user-friendly-access-denied-message)

### Task 1: Add a value to the Folder Usage property

Perform this task on CL1.

1. On **VN1-SRV10**, add the value **Setup Files** to the classification property **Folder Usage** (```FolderUsage_MS```).

    [Adding a value to a classification property](../General/Adding-a-value-to-a-classification-property.md)

### Task 2: Set the Folder Usage property

Perform this task on CL1.

1. On **VN1-SRV10**, set the folder usage property as follows.

    | Folder                | Folder Usage |
    |-----------------------|--------------|
    | D:\\Shares\\Users     | User Files   |
    | D:\\Shares\\Finance   | Group Files  |
    | D:\\Shares\\IT        | Group Files  |
    | D:\\Shares\\Marketing | Group Files  |

    [Setting folder management properties](../General/Setting-folder-management-properties.md)

### Task 3: Create an Access Denied Assistance Message for a folder

Perform this task on CL1.

1. On **VN1-SRV10**, set the property **Access-Denied Assistance Message** (```AccessDeniedMessage_MS```) of **D:\\Shares\\Finance** to **Access to finance data is restricted. Please contact the finance manager to gain access.**

    [Setting folder management properties](../General/Setting-folder-management-properties.md)

### Task 4: Verify the user-friendly access denied message

Perform this task on CL2.

1. In **File Explorer**, navigate to **\\\\VN1-SRV10**.
1. In \\\\VN1-SRV10 double-click **Marketing**.

    > You should see a custom error message as in [figure 1].

    ![Access denied message with a standard assistance message][figure 1]

    *Figure 1: Access denied message with a standard assistance message*

1. In \\\\VN1-SRV10 double-click **Finance**.

    > You should see a custom error message as in [figure 2].

    ![Access denied message with a folder-specific assistance message][figure 2]

    *Figure 2: Access denied message with a folder-specific assistance message*

## Exercise 4: Manage classification

1. [Add a local property](#task-1-add-a-local-property) named Confidentiality with the possible values Confidential, PII, and Secret.
1. [Create classification rules](#task-2-create-classification-rules) for all group files according to the table below.

    | Rule name                                          | Confidentiality | Expression Type | Expression  |
    |----------------------------------------------------|-----------------|-----------------|-------------|
    | On payroll set confidentiality to PII              | PII             | String          | payroll     |
    | On vertraulich set confidentiality to confidential | Confidential    | String          | vertraulich |
    | On tax set confidentiality to secret               | Secret          | String          | tax         |

1. [Run the classification](#task-3-run-the-classification)

### Task 1: Add a local property

Perform this task on CL1.

1. On **VN1-SRV10**, create the local classification property **Confidentiality** of the type **Single Choice** with the possible values **Confidential**, **PII**, and **Secret**.

    [Creating a local classification property](../General/Creating-a-local-classification-property.md)

### Task 2: Create classification rules

Perform this task on CL1.

1. On **VN1-SRV10**, create the classification rules according to the table in the exercise overview. The rules apply to the property **Confidentiality**, the classification method **Content Classifier**, and the folder usage **Group Files** and **User Files**.

    [Creating classification rules](../General/Creating-classification-rules.md)

### Task 3: Run the classification

Perform this task on CL1.

You will verify the classification in the next exercise.

1. On **VN1-SRV10**, run the classification.

    [Running the classification](../General/Running-the-classification.md)

## Exercise 5: Create storage reports

1. [Schedule a report task](#task-1-schedule-a-report-task) including all default reports for every Monday at 7:00 and run the task.
1. [Review the reports](#task-2-review-the-reports)

    > Which files are confidential, secret, or contain PII?

    > Why does the file screen audit report not list anything?

    > What are the largest files?

### Task 1: Schedule a report task

Perform this task on CL1.

1. On **VN1-SRV10**, create the storage report task **All reports** and run it. Use the following settings.

    | Setting  | Value                                                                        |
    |----------|------------------------------------------------------------------------------|
    | Reports  | All default reports and **Files by Property** (property **Confidentiality**) |
    | Scope    | **Group Files** and **User Files**                                           |
    | Schedule | Every Monday at **07:00**, limited to 2 hours                                |

    [Scheduling a storage report task](../General/Scheduling-a-storage-report-task.md)

### Task 2: Review the reports

Perform this task on CL1.

1. In **File Explorer**, navigate to **\\\\VN1-SRV10\\IT\\StorageReports\\Interactive**.
1. Review each report.

    > Which files are confidential, secret, or contain PII?

    > The file screen audit report does not list anything, because there are no violations of file screens.

    > What are the largest files?

## Exercise 6: Create a file management task

1. [Create a file management task to archive files](#task-1-create-a-file-management-tasks-to-archive-files) with any confidentiality level 365 days after they have been last modified to D:\Archive.
1. [Run the file management task](#task-2-run-the-file-management-task)
1. [Review the results of the file management task](#task-3-review-the-results-of-the-file-management-task)

    > Which files expired?

[figure 1]: ../../images/Access-Denied-Assistance-Message.png
[figure 2]: ../../images/Access-Denied-Assistance-Message-folder.png
