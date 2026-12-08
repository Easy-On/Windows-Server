# Lab: Data Deduplication

## Required VMs

* VN1-SRV1
* VN1-SRV4
* VN1-SRV10
* CL1

## Setup

On **CL1**, sign in as **ad\Administrator**.

## Introduction

As storage spaces on the file server is valuable, Adatum want to save space using data deduplication.

## Exercises

1. [Install and configure Data Deduplication](#exercise-1-install-and-configure-data-deduplication)
1. [Test deduplication](#exercise-2-test-deduplication)

## Exercise 1: Install and configure Data Deduplication

1. [Install the Data Deduplication role service](#task-1-install-the-data-deduplication-role-service) on VN1-SRV10
1. [Configure deduplication](#task-2-configure-deduplication) on volume D: and set the minimum age for deduplicated files to 0

### Task 1: Install the Data Deduplication role service

Perform this task on CL1.

1. Install the role service **Data Deduplication** (```FS-Data-Deduplication```) on **VN1-SRV10**.

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

### Task 2: Configure deduplication

Perform this task on CL1.

1. On **VN1-SRV10**, enable deduplication on volume **D:** with the usage type **General purpose file server** (```Default```) and set the minimum file age to **0** days.

    [Configuring data deduplication](../General/Configuring-data-deduplication.md)

1. Take a note of the current savings rate of volume **D:**.

    [Viewing data deduplication savings](../General/Viewing-data-deduplication-savings.md)

## Exercise 2: Test deduplication

1. [Run optimization](#task-1-run-optimization) on VN1-SRV10
1. [Validate deduplication](#task-2-validate-deduplication)

    > How much space was saved by deduplication?

### Task 1: Run optimization

Perform this task on CL1.

1. On **VN1-SRV10**, run the optimization job on volume **D:**.

    [Running a data deduplication job](../General/Running-a-data-deduplication-job.md)

### Task 2: Validate deduplication

Perform this task on CL1.

1. On **VN1-SRV10**, view the deduplication savings of volume **D:**.

    [Viewing data deduplication savings](../General/Viewing-data-deduplication-savings.md)

    > The saved space should be a few MB at least.
