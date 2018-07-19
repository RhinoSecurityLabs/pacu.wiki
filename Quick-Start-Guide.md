# Table of Contents
###
1. **[Quick Start Guide](#quick-start-guide)**
   1. [Download Pacu](#1-download-pacu)
   2. [Change to Pacu's Directory](#2-enter-pacu-directory)
   3. [Installation](#3-installation)
   4. [Start Pacu](#4-start-pacu)
   5. [Set Keys](#5-set-aws-keys)
   6. [Running Modules](#6-running-modules)
2. **[Creating AWS Keys](#creating-aws-keys)**
   1. [IAM User Dashboard](#1-go-to-iam-user-dashboard)
   2. [Add User](#2-click-add-user-button)
   3. [Enter Information](#3-enter-user-name-and-access-type)
   4. [Set Permissions](#4-set-permissions)
   5. [Review User Creation](#5-review-user-creation)
   6. [Confirm User Creation](#6-confirm-user-creation)
3. **[Example Scenarios](#example-scenarios)**

###

# Quick Start Guide

## 1. Download Pacu
Pacu can be downloaded either through downloading Pacu as a zip file and extracting it to a directory of your choice, or by using Git and cloing the repository. This guide will use Git to download Pacu.

**Git Install:**

![Git Install](images/quickstart/gitclone.gif)

## 2. Enter Pacu Directory
  ![Pacu Directory](images/quickstart/pacu_dir.png)

## 3. Installation

Type `bash install.sh` to install Pacu. If you do not meet the requirements to run Pacu, you will be notified. 

![Bash Install](images/quickstart/bashinstall.gif)

## 4. Start Pacu
Enter `python3 pacu.py` to launch Pacu.

![Pacu First Run](images/quickstart/pacu_first_launch.gif)

### The first time launch Pacu will go through these steps:
<img src="images/quickstart/first_run.png" height ="75">

1. Creation of database. This is done automatically, no user input required.

2. Enter in a session alias to store captured data and command logs.
    - We will use **TestSession** for the purposes of this guide.

## 5. Set AWS Keys

This step will set an AWS keypair to test against. If you do not know how to create AWS keys, click [here](#creating-aws-keys)

1. **Key alias** - Used internally within Pacu and is associated with a AWS key pair. Has no bearing on AWS permissions.

2. **Access Key** - Generated from an AWS User

3. **Secret Key** - Secret key associated with access key. Omitted in image.

4. *(Optional)* **Session Key** serves as a temporary access key to access AWS services.

    ![Image of set_key generation](images/quickstart/set_keys.png)
	

## 6. Running Modules

- List of modules can be brought up with 'ls'

  ![ls_output](images/quickstart/ls_output.png)

- Running enum_ec2

  A module can be executed in the format `run <module_name> [--keyword-arguments]`

  This guide uses a set of created AWS keys and permissions created during the following [guide](#creating-aws-keys) to enumerate networking and instance data for the given account for all regions automatically.

  ![enum_ec2](images/quickstart/enum_ec2.gif)   
	
   
# Creating AWS Keys

## 1. Go to IAM User Dashboard
Sign into your AWS account and go to the following page :		 

https://console.aws.amazon.com/iam/home?region=us-east-1#/users

## 2. Click "Add user" Button

![IAM Users](images/quickstart/iam_users.png)

## 3. Enter "User name" and "Access type"

The 'User name' is what will be used to reference a particular user's access in AWS. An important step here is to allow **Programmatic access** to generate a key-pair that will be used to programmatically access AWS services.

![IAM Landing](images/quickstart/iam_adduser.png)

## 4. Set Permissions

For this guide we will attach a policy directly to our created User.

Enter "EC2Read" to filter out existing, default Policies and check the box next to **AmazonEC2ReadOnly**
![set permissions](images/quickstart/attach_policy.png)

## 5. Review User Creation

Ensure that your page looks similar to the following image.

![Review User](images/quickstart/review_user.png)

## 6. Confirm User Creation

![Confirm User](images/quickstart/confirm_user.png)

# Example Scenarios

Disrupt GuardDuty and CloudTrail monitoring with disrupt_monitoring and then inject a malicious formula into CloudTrail event history with cloudtrail_csv_injection.

Run enum_ec2 to get data on EC2 instances, then run backdoor_ec2_sec_groups to gain access to hosted services that were otherwise blocked.

Run download_lightsail_ssh_keys and use the default SSH key pair to try to connect to any existing instances.

Escalate to administrator with privesc_scan and then establish backdoor persistence with backdoor_users_keys and backdoor_users_password.