### CSA - Lab - Bastion Host, NAT Gateway and ALB 

NAT Gateway must be associated with Elastic IP address.
Note: In order to use your NAT gateway, ensure that you edit your route tables to include a route with the following NAT gateway. 

ssh-add -K key-pair.pem --> this command will add key-pair file to EC2 instances and allow me to access EC2 from bastion host and Ec2 instances from private subnet.

ssh -A ec2-user@BASTION-HOST-PUBLIC-IP --> this command will directly use earlier attached key and allow us to connect to EC2 instances.

once we are inside the bastion host we can use below command to login to private Ec2 instance.
ssh ec2-user@PRIVATE-IP-OF-EC2-INSTANCE


