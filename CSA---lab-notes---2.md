### Create an Auto Scaling Group and Application Load Balancer in AWS

ALB --> major components that are required are:
name, 
scheme --> two opetions, internet-facing or internal
IP address type
Listner port --> port 80 for http, ssh port 22, https port 443, etc.
VPC -->
AZ --> and subnet for each AZ

If we select https as our listner port, then traffic will be secure and we can Configure Security Settings in step 2 of the configuration.
In-case of https we need to provide certificate details like, certficate name, type, private key, body, chain all these are pem encoded. and apply ELB security policy if anything already pre-configured.

Now we can either create a SG or we can select any existing SG.

Configure Routing --> 
Your load balancer routes requests to the targets in this target group using the protocol and port that you specify, and performs health checks on the targets using these health check settings. Note that each target group can be associated with only one load balancer.

next, Register Targets --> means, need to either manually register instnaces here in TG or use Auto Scaling to launch instances automatically.

Register targets with your target group. If you register a target in an enabled Availability Zone, the load balancer starts routing requests to the targets as soon as the registration process completes and the target passes the initial health checks.
 
