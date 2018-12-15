### Create an Auto Scaling Group and Application Load Balancer in AWS

ALB --> major components that are required are:
name for ALB
scheme --> two options: internet-facing or internal
IP address type --> IPv4 or IPv6
Listener port --> port 80 for http, ssh port 22, https port 443, etc.
VPC --> in which VPC this ALB is created
AZ --> and subnet for each AZ

If we select https as our listener port, then traffic will be secure and we can Configure Security Settings in step 2 of the configuration.
In-case of https we need to provide certificate details like, certificate name, type, private key, body, chain all these are pem encoded. and apply ELB security policy if anything already pre-configured.

Now we can either create a SG or we can select any existing SG.

Configure Routing --> this is where ALB pass all request to targets (instance, IP, lambda)
      Your load balancer routes requests to the targets in this target group using the protocol and port that you specify, and performs health checks on the targets using these health check settings. Note that each target group can be associated with only one load balancer.

next, Register Targets --> means, need to either manually register instances here in TG or use Auto Scaling to launch instances automatically.

Register targets with your target group. If you register a target in an enabled Availability Zone, the load balancer starts routing requests to the targets as soon as the registration process completes and the target passes the initial health checks.
 
### Now creating an auto scaling group 
Benefits of Auto Scaling --> Automated Provisioning, Adjustable Capacity, Launch Template Support
the launch template that your Auto Scaling group will use to launch your EC2 instances.
process of creating Launch Configuration --> we create launch configuration so that every instance in our auto scaling group will meet this minimum configuration setting. 

--> select AMI --> select instance type --> add user data scripts --> assign IP address type --> EBS root volume -->
After submitting Launch Configuration, now we need to create auto scaling group.

Steps for creating auto scaling group -->
Group name --> group size (how many instances in group) --> VPC --> subnet (AZ) --> allow traffic from ALB
--> select target group --> now configure scaling policy 
Here we are creating our own new policy but we can use even any existing policy if needed.
now configure how your group size should increase, means based on what configuration.
Here we can create alarm and based on that ASG will add instances.
we can create SNS notifications for everything here.

 