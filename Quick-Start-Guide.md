## Getting Started with Pacu

# 1. Quick Start Guide

1. Download the source as a zip file from https://github.com/RhinoSecurityLabs/pacu, and extract to ./pacu.

2. Change into the Pacu Directory
   
   [[/images/quickstart/02.png|Image of PacuDirectory]]
   ![Image of Pacu Directory](/images/quickstart/02.png)

3. Install module dependencies with Pip
	
	 Type `pip3 install -r requirements.txt` to automatically download any required modules.

   ![Image of Pacu Directory](images/quickstart/03.png)

4. Start Pacu by running pacu.py

   The first time launch Pacu will go through these steps:
   
   1. Creation of database. This is done automatically, no user input required.
  
   2. Enter in a session alias to store captured data and command logs.
      
	  
      ![Image of first session launch](images/quickstart/04.png)
  
5. Pacu shell home

   ![Shell Home](images/quickstart/05.png)

6. set_keys
   
   1. Key alias - Used internally within Pacu and is associated with a AWS key pair. Has no bearing on AWS permissions.
   
   2. Access Key - Generated from an AWS User
   
   3. Secret Key - Secret key associated with access key. Omitted in image.
   
   4. (Optional) Session Key serves as a temporary access key to access AWS services, it is usually unneeded.
    
      ![Image of set_key generation](images/quickstart/06.png)
   
7. Running Modules

   - List of modules can be brought up with 'ls'
   
     ![Image of ls_output](images/quickstart/07a.png)
   
   - Running enum_ec2

     ![Image of ls_output](images/quickstart/07b.png)
   
	
   
	

## Example Scenarios

Disrupt GuardDuty and CloudTrail monitoring with disrupt_monitoring and then inject a malicious formula into CloudTrail event history with cloudtrail_csv_injection.

Run enum_ec2 to get data on EC2 instances, then run backdoor_ec2_sec_groups to gain access to hosted services that were otherwise blocked.

Run download_lightsail_ssh_keys and use the default SSH key pair to try to connect to any existing instances.

Escalate to administrator with privesc_scan and then establish backdoor persistence with backdoor_users_keys and backdoor_users_password.