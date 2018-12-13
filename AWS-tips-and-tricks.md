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


