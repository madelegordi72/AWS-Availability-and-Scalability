# Automated Scaling with Load Balancers: Web Server Availability and Scalability

This project deploys a web server behind an Application Load Balancer and an Auto Scaling group. The group spans three Availability Zones and scales on average CPU utilization, so the service stays available and adds capacity under load.

**Skill:** Serving Web Server with Availability and Scalability
**Course:** IT 442 Cloud Computing, George Mason University (Lab 7)

## Architecture

Internet → Application Load Balancer (`lab7-ASG-1`, internet-facing) → Target group → Auto Scaling group (min 1, max 3) → EC2 instances (`t2.micro`) across us-east-1a, us-east-1b, and us-east-1c

## Steps

### 1. Create the VPC security group
- Name: `MySecurityGroupLab7`
- Description: "allow ssh and http"
- Inbound rule: HTTP (port 80) from anywhere (IPv4)

### 2. Create the launch template
- Name: `launch-temp-forlab7`
- Instance type: `t2.micro`
- Security group: `MySecurityGroupLab7`
- Description: "template to scale my ec2"

### 3. Create the Auto Scaling group
- Name: `madeleineautoscalinggroup`
- Launch template: `launch-temp-forlab7` (default version)

### 4. Attach a new load balancer
- Load balancer type: Application Load Balancer (HTTP/HTTPS)
- Name: `lab7-ASG-1`
- Scheme: Internet-facing
- Target group created with the load balancer: `madeleine-auto-scaling-group-1`

### 5. Configure scaling
- Desired capacity: min 1, max 3
- Scaling policy: target tracking
- Policy name: "Target Tracking Policy"
- Metric: Average CPU utilization
- Target value: 40%
- Instance warmup: 60 seconds

### 6. Attach the security group to the load balancer
- Added the lab security group to the load balancer's security settings so HTTP traffic reaches it.

## Verification

| Check | Result |
|---|---|
| Auto Scaling group creation | Created; capacity scaled from 0 to 3 instances |
| Load balancer target group | Attached; activity history shows "Updating load balancers/target groups: Successful" |
| Instance lifecycle and health | All three instances InService and Healthy |
| Load balancer DNS | Returned "AWS Zone: us-east-1c" and then "AWS Zone: us-east-1a" on repeated requests, showing traffic was served by different instances in different zones |
| Load balancer state | Active |

### Failover test
- Ran `stress-ng` on one instance to drive CPU utilization up. The run completed in about 8 minutes (481 seconds), and the instance reported 2/2 status checks passed afterward.
- After waiting about 5 minutes, the instance's status checks passed again, and the web server continued to respond through the load balancer.

## Notes

- Instance IDs, account numbers, IP addresses, and security group IDs have been redacted.
- The load balancer and target group are named `lab7-ASG-1` and `madeleine-auto-scaling-group-1`. The Auto Scaling group name in the console is `madeleineautoscalinggroup`.

## Cleanup

Delete the Auto Scaling group (this terminates its instances), then the load balancer, target group, launch template, and security group after grading to avoid charges.
