## Getting Started with Pacu

# 1. Quick Start Guide

1. Download the source as a zip file from https://github.com/RhinoSecurityLabs/pacu, and extract to ./pacu.

2. Change into the Pacu Directory
   
   ![Image of Pacu Directory]()

3. pip3 install requirements.txt

   ![Image of Pacu Directory](images/pip_comp_short.png)

4. python pacu.py

   The first time launch Pacu will require these steps:
   
   1. Database creation is handled automatically
  
   2. New Session Name
  
5. Pacu shell home

6. set_keys
   
   ![Image of set_key generation]()
   
   1. Key alias
   
   2. Access Key
   
   3. Secret Key
   
   4. (Optional) Session Key
   
7. Running Modules

   - List of modules can be brought up with 'ls'
   
     ![Image of ls_output](images/ls_output.png)
   
   
   - Running enum_ec2
   
	

## Example Scenarios

Disrupt GuardDuty and CloudTrail monitoring with disrupt_monitoring and then inject a malicious formula into CloudTrail event history with cloudtrail_csv_injection.

Run enum_ec2 to get data on EC2 instances, then run backdoor_ec2_sec_groups to gain access to hosted services that were otherwise blocked.

Run download_lightsail_ssh_keys and use the default SSH key pair to try to connect to any existing instances.

Escalate to administrator with privesc_scan and then establish backdoor persistence with backdoor_users_keys and backdoor_users_password.