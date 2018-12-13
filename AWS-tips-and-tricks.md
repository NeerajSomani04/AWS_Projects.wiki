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




