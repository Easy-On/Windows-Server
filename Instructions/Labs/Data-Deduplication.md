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

1. On **CL1**, install the role service **Data Deduplication** (```FS-Data-Deduplication```) on **VN1-SRV10**.

    [Installing roles and features on Windows Server](../General/Installing-roles-and-features-on-Windows-Server.md)

1. On **CL1**, enable deduplication on volume **D:** of **VN1-SRV10** with the usage type **General purpose file server** (```Default```) and set the minimum file age to **0** days.

    [Configuring data deduplication](../General/Configuring-data-deduplication.md)

1. On **CL1**, take a note of the current savings rate of volume **D:** of **VN1-SRV10**.

    [Viewing data deduplication savings](../General/Viewing-data-deduplication-savings.md)

## Exercise 2: Test deduplication

1. On **CL1**, run the optimization job on volume **D:** of **VN1-SRV10**.

    [Running a data deduplication job](../General/Running-a-data-deduplication-job.md)

1. On **CL1**, view the deduplication savings of volume **D:** of **VN1-SRV10**.

    [Viewing data deduplication savings](../General/Viewing-data-deduplication-savings.md)

    > How much space was saved by deduplication? The saved space should be a few MB at least.
