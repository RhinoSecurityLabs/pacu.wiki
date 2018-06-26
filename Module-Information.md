## Recon 
### buckethead_s3_enum
> **Enumerates/bruteforces S3 buckets based on different parameters.**
>
> This module produces bucket name permutations based on a given name and a list of keywords. If bruteforcing, the keyword list is downloaded automatically from RhinoSecurityLabs, otherwise the module can refer to a user-supplied list of keywords. After the bucket name list is created, the combinations are tested and 2 lists of buckets are recorded: buckets that exist, and buckets that are listable. 

### confirm_permissions
> **Tries to get a confirmed list of permissions for the current user.**
>
> User permissions are obtained from the user, group the user belongs to, attached policies to the user, or attached policies to the group.
### download_ec2_userdata
> **Downloads user data from EC2 instances.**
>
> EC2 information is downloaded to **core/sessions/[session.name]/downloads/user_data.txt.** **Only** [User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) is obtained from this module. This information is basically a shell script that is provided for the instance to run when the instance is launched. The module contains a dependency on the enum_ec2 module which provides the list of ec2 instances to query against.
### enum_cloudtrails
> **Enumerates CloudTrail trails, mainly for other modules.**
>
> [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) is an AWS service that captures log data and saves it to S3 buckets. 
### enum_ebs_volumes_snapshots
> **Enumerates EBS volumes and snapshots and logs any without encryption.**
>
> [Volumes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSVolumes.html) and [Snapshots](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html) are data stores for [Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html). Volumes are treated similarly to a physical hard drive that is swappable between machines and maintains its state separate from a specific EC2 instance. Snapshots are incremental backups of volumes and contain the updated data changes of a volume.
### enum_ec2
> **Gather data from EC2 instances**
>
> This module is designed to take a set of user keys and query relevant information to get a better understanding of the network architecture for a target's account. By default, all information is automatically received, but arguments can be passed to filter out specific results. Before any calls to AWS itself are ran, dryruns are performed to ensure that the user has the proper permissions to run the commands rather than failing during the module's execution.
### enum_ec2_termination_protection
> **Gather a list of EC2 instances without termination protection.**
>
> EC2 termination protection assigns an additional verification step before an instance can be deleted. This module scans all EC2 instances in the specified regions and checks each instance individually for the termination protection attribute. 
### enum_elb_logging
> **Gather a list of Elastic Load Balancers and Elastic Load Balancers with logging disabled**
>
> This module is designed to gather a list of all elastic load balancers and store the data found in the Pacu database. Mulitple calls might be necessary, but the module ensures that all load balancers are stored in increments of 400. After all of the load balancers have been collected and stored in the database, each individual load balancer is checked and the load balancers that have logging disabled are stored in the database.
### enum_glue
> **Enumerates Glue connections, crawlers, databases, development endpoints, and jobs.**
>
> [Glue](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html) is an AWS service that builds and manages data warehouses. This module examines Glue for any possible security vulnerabilities. Connection information displays any relevant connection information from Glue to other data sources. [Crawlers](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html) contain information on the databases they gather raw data from, their schedule, any schema information on the tables they crawl, and especially their targets. [DevEndpoints](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-dev-endpoint.html#aws-glue-api-dev-endpoint-DevEndpoint) contain information on Glue endpoints and their relevant network and authentication information. [Database](https://docs.aws.amazon.com/glue/latest/webapi/API_Database.html) objects are also queried which contain descriptions and where they are located.
### enum_monitoring
> **Detects monitoring and logging capabilities.**
>
> This module gathers information from AWS [Shield](https://aws.amazon.com/shield/)(DDoS Protection), [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)(Security Auditing), and [GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)(Log monitoring). If there is a Shield subscription in place, this module will collect data related to the length of the subscription and any protection limits. Cloud trail data includes relevant information including any S3 buckets where the logs are delivered, and whether the logs are checked for [validation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html) that they have not been tampered with. Any GuardDuty information would relate to detector IDs and their respective regions where they are active. 
### enum_users_roles_policies_groups
> **Enumerates users, roles, customer-managed policies, and groups.**
>
> This module collects information from all users, roles, *custom* policies, and groups. Only custom policies set by customers are captured, default AWS provided policies are skipped over.
### get_credential_report
> **Generates and downloads an [IAM credential report](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html#id_credentials_understanding_the_report_format).**
>
> The credential report is produced by AWS/IAM, the report is decoded by the module in a CSV format, and downloaded to the respective **core/sessions/{session.name}/downloads** folder. The fields contained include are user,
   arn, user password information, mfa status, access_key information, certification information, and more.
### s3_bucket_dump
> **Enumerate and dumps files from S3 buckets.**
>
> This module downloads either, all files for a user's buckets, selected files in a given file with a format of filename.ext@bucketname separated by lines, or all files for every of the user's buckets. Great care must be taken when downloading files because terabytes of data could potentially be downloaded. 
> Files are downloaded at **core/sessions/{session.name}/downloads/s3_dump/{bucket}/{s3_obj_key}**. 
> File names are downloaded to **core/sessions/{sesion.name}/downloads/s3_dump/s3_bucket_dump_file_names.txt**

***
	
## Post Exploitation
### add_ec2_startup_sh_script
> Stops and restarts EC2 instances to execute code.
### backdoor_ec2_sec_groups
> Adds backdoor rules to EC2 security groups.
### cloudtrail_csv_injection
> Inject malicious formulas/data into CloudTrail event history.
### download_lightsail_ssh_keys
> Downloads Lightsails default SSH key pairs.

***

## Escalation
### backdoor_assume_role
> Creates assume-role trust relationships between users and roles.
### privesc_scan
> An IAM privilege escalation path finder and abuser.

***

## Persistence
### backdoor_users_keys
> Adds API keys to other users.
### backdoor_users_password
> Adds a password to users without one.

***

## Logging
### dl_cloudtrail_event_history
> Downloads CloudTrail event history to JSON files.