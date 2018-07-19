1. [Quick Start Guide](#quick-start-guide)
   1. Download the Source
   2. Change into the Pacu Directory
   3. Run bash install.sh
   4. Start Pacu
   5. Set Keys
   6. Running Modules
2. [Creating AWS Keys](#creating-aws-keys)
   1. IAM User Dashboard
   2. Add User
   3. Enter Information
   4. Set Permissions
   5. Review User Creation
   6. Confirm User Creation
3. [Example Scenarios](#example-scenarios)

# Quick Start Guide

## 1. Download the Source

**Git Install:**

![Git Install](images/quickstart/gitclone.gif)

## 2. Change into the Pacu Directory
  ![Pacu Directory](images/quickstart/pacu_dir.png)

## 3. Run bash install.sh

![Bash Install](images/quickstart/bashinstall.gif)

## 4. Start Pacu by running pacu.py

![Pacu First Run](images/quickstart/pacu_first_launch.gif)

### The first time launch Pacu will go through these steps:
<img src="images/quickstart/first_run.png" height ="75">

1. Creation of database. This is done automatically, no user input required.

2. Enter in a session alias to store captured data and command logs.
    - We will use **TestSession** for the purposes of this guide.

## 5. set_keys

This step will set an AWS keypair to test against. If you do not know how to create AWS keys, click [here](#creating-aws-keys)

1. **Key alias** - Used internally within Pacu and is associated with a AWS key pair. Has no bearing on AWS permissions.

2. **Access Key** - Generated from an AWS User

3. **Secret Key** - Secret key associated with access key. Omitted in image.

4. *(Optional)* **Session Key** serves as a temporary access key to access AWS services.

    ![Image of set_key generation](images/quickstart/set_keys.png)
	

## 6. Running Modules

- List of modules can be brought up with 'ls'

![Image of ls_output](images/quickstart/07a.png)

- Running enum_ec2

![Image of ls_output](images/quickstart/07b.png)
   
	
   
# Creating AWS Keys

## 1. Go to IAM User Dashboard
Sign into your AWS account and go to the following page :		 

https://console.aws.amazon.com/iam/home?region=us-east-1#/users

## 2. Click "Add user" Button

![IAM Users](images/quickstart/iam_users.png)

## 3. Enter "User name" and "Access type"

The 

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