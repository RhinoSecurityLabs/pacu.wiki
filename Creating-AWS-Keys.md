## Steps
1. [IAM Dashboard](#1-go-to-iam-user-dashboard)
1. [Add a New User](#2-click-add-user-button)
1. [Setting Access Type](#3-enter-user-name-and-access-type)
1. [Setting Permissions](#4-set-permissions)
1. [Reviewing User Creation](#5-review-user-creation)
1. [Confirmation](#6-confirm-user-creation)
***

### 1. Go to IAM User Dashboard
Sign into your AWS account and go to the following page :		 

https://console.aws.amazon.com/iam/home?region=us-east-1#/users

### 2. Click "Add user" Button

![IAM Users](images/quickstart/iam_users.png)

### 3. Enter "User name" and "Access type"

The 'User name' is what will be used to reference a particular user's access in AWS. An important step here is to allow **Programmatic access** to generate a key-pair that will be used to programmatically access AWS services.

![IAM Landing](images/quickstart/iam_adduser.png)

### 4. Set Permissions

For this guide we will attach a policy directly to our created User.

Enter "EC2Read" to filter out existing, default Policies and check the box next to **AmazonEC2ReadOnly**
![set permissions](images/quickstart/attach_policy.png)

### 5. Review User Creation

Ensure that your page looks similar to the following image.

![Review User](images/quickstart/review_user.png)

### 6. Confirm User Creation

![Confirm User](images/quickstart/confirm_user.png)
