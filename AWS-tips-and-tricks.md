AWS tips and tricks

EC2 --> t2 

User Data scripts
#!/bin/bash --> as this is a bash scripts, it has to start with this
sudo yum update -y --> updating yum installer command setup
sudo yum install -y httpd --> installing apache webserver
sudo service httpd start --> starting apache webserver
sudo chkconfig httpd on --> this will check apache webserver if httpd not turned-on then restart the apache at the time of EC2 instance reboot everytime.

Whenever we create an access key for a user to connect to EC2, its public part directly stored to EC2 instance and we need to connect using the private part of the key-pair. which is .pem file. with 400 permission.

The default name that amazon creates for EC2 instances is ec2-user. Hence, in order to login to EC2 we need to use this.
command to log-in to EC2 operating system through ssh:
>> ssh -i key-pair.pem ec2-user@public-ip-of-ec2 

if you connected properly you can run any eligible command to work on ec2.
 
Will check soon how to connect to EC2 using specific User - Access key ID/ secrete access key

### how to create a custom AMI 

1. First launch an EC2 instance with most suitable already available AMI.
2. install http and php web server to the EC2
3. to create a php page, we need to add ec2-user to apache group, so that php  page should be added to apache webserver
sudo usermod -a -G apache ec2-user
4. below command will change the permission of the page at specified location for the specified user, so that this user now can add specific page to the server.
sudo chown -R ec2-user:apache /var/www
5. By running below command we can configure a php page under html:
echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php 
6. Now, on the browser type, ip-address/phpinfo.php . and it will launch default php page
7. now select the instance and under the actions tab, select create image for the instance. this option will create an AMI for EC2 instnace and this will be specific to region where we created image. we can copy this image to use in any other region.
8. This image is now aailable in myAMI and custom AMI tab of launch instance section. we can use it to launch our new instances.

## Need to learn about EC2 placement groups??
Placement groups helps If you are designing an application that requires fast (10 - 25Gbps), low-latency connections between EC2 instances, what EC2 feature should you use?

Which feature of Intel processors help to encrypt data without significant impact on performance?
Answer: AES-NI provide hardware acceleration of encryption.

TSX -->
Turbo Boost -->
Advanced Vector Extensions (AVX) --> allow the CPU to perform faster when crunching large amounts of floating point data, such as scientific simulations.

EFS now allows you to instantly provision the throughput required 

Create VPC from Scratch -->
1. We can just create VPC based on any given CIDR block range. means give IP range for VPC to communicate within.
2. "Tenancy" option in the VPC will allow us to create a dedicated VPC or default VPC.
3. then we can create an Internet Gateway and attach it to earlier created VPC.
Below is CLI command for doing the same:
aws ec2 attach-internet-gateway --vpc-id "vpc-026ccc403bbe72977" --internet-gateway-id "igw-020afc757cff1c452" --region us-east-1
4. Now need to create subnet. Subnet requires fields are VPC, AZ and CIDR block range.
5. There will always be a default route table but we should never use that and never touch that. Create new one for our use.
6. Create 2 Route table, one public and one private. Connect public route table with IGW.
one subnet can be associated with only one Route table. by default all subnet are associated with default route table, until they explicitly get associated with other route table.
--> to attach IGW to public route table we need to add a new route in the public route table. This route requires destination CIDR (0.0.0.0/0) which means any IP address over the internet and target will be IGW that we created earlier. Means, traffic that targeted from or to IGW can be from or to any destination.
7. Now security feature of VPC --> Security Group (Stateful) and NACL (Stateless).
   Security Group (Stateful) --> means, any incoming allowed traffic will be automatically allowed to go out. States are maintained for each request. Its a best practice to leave default security group and create new SG as needed.
   NACL (Stateless) --> states are not maintained for each request and hence requires ALLOW and DENY both rules in the table. Its a best practice to leave default NACL and create new NACL as needed.

--> why we have one common SG created across all public subnet or instances inside public subnet. because usually we deploy our application with auto-scaling feature enabled. which allows any request to go to any available instances. and hence SG can allow traffic to any instance/subnet.
--> but for private subnet we usually run back-end services and hence those require specific Security rules and hence separate SG is required for each private subnet.


