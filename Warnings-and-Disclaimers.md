# Modules which make changes to target environments

These following modules make changes to the AWS environment that you may want to revert when done working with them (IE:  change security group settings).

  * backdoor_assume_role
  * privesc_scan
  * disrupt_monitoring
  * backdoor_users_keys
  * backdoor_users_password
  * add_ec2_startup_sh_script
  * backdoor_ec2_sec_groups
  * get_credential_report
  * create_api_gateway_keys
  * generate_lightsail_ssh_keys
  * generate_temp_lightsail_access
  * sysman_ec2_rce

# Disclaimers

* To the best of our knowledge Pacu's capabilities are compliant with the AWS Acceptable Use Policy, but as a flexible and modular tool we cannot guarantee this will be true in every situation. It is entirely your responsibility to ensure that how you use Pacu is compliant with the AWS Acceptable Use Policy.
* Depending on what AWS services you use and what your planned testing entails, you may need to [request authorization from Amazon](https://aws.amazon.com/security/penetration-testing/) prior to actually running Pacu against your infrastructure. Determining whether or not such authorization is necessary is your responsibility.
* As with any cybersecurity tool, it is your responsibility to make sure you are fully authorized to access the computer systems and networks against which Pacu is being run.
* Pacu is software that comes with absolutely no warranties whatsoever. By using Pacu, you take full responsibility for any and all outcomes that result.