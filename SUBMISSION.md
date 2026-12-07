# Submission

Fork URL: https://github.com/myhuyenbubevo/devops-lab-aws-alb-asg

## Files to commit

- [x] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Terminate one server on purpose and paste the Auto Scaling activity history and a loop of `curl` against the load balancer during the replacement. Did any request fail? What decides how many?

**Your answer:**

buvo@LAPTOP-HJM98DG3:~/devops-lab-aws-alb-asg$ for i in 1 2 3 4 5 6; do curl -s http://$DNS/healthz; echo; done
{"status":"ok","version":"i-0de202cc3977874cb","uptime_seconds":682.76}
{"status":"ok","version":"i-0b4f719eaf5c66686","uptime_seconds":798.23}
{"status":"ok","version":"i-0de202cc3977874cb","uptime_seconds":683.27}
{"status":"ok","version":"i-0b4f719eaf5c66686","uptime_seconds":798.73}
{"status":"ok","version":"i-0b4f719eaf5c66686","uptime_seconds":798.96}
{"status":"ok","version":"i-0de202cc3977874cb","uptime_seconds":683.98}

buvo@LAPTOP-HJM98DG3:~/devops-lab-aws-alb-asg$ aws autoscaling describe-scaling-activities --auto-scaling-group-name clippy-web-$H --max-items 5 --query 'Activities[].[Description,Cause]' --output text
Launching a new EC2 instance: i-0de202cc3977874cb       At 2026-12-07T18:30:54Z an instance was launched in response to an unhealthy instance needing to be replaced.
Terminating EC2 instance: i-01b6564e2738a74c5   At 2026-12-07T18:30:54Z an instance was taken out of service in response to an ELB system health check failure.
Launching a new EC2 instance: i-0b4f719eaf5c66686       At 2026-12-07T18:28:53Z an instance was launched in response to an unhealthy instance needing to be replaced.
Terminating EC2 instance: i-0b9a6d84356731379   At 2026-12-07T18:28:52Z an instance was taken out of service in response to an ELB system health check failure.
Launching a new EC2 instance: i-01b6564e2738a74c5       At 2026-12-07T18:22:52Z an instance was launched in response to an unhealthy instance needing to be replaced.
None

### Q2. Show the security groups: why does the instance group allow port 80 from the load balancer's group and not from the world?

**Your answer:**

If the instance security group (clippy-web-my) allowed port 80 from the world (0.0.0.0/0), anyone who discovered a server's public IP could bypass the load balancer, hit a single instance directly, or circumvent load-balancer-level protections (like WAF/TLS termination). By referencing the load balancer's security group (sg-0ad6a685eea8a5384) instead, the servers only accept traffic that was routed through the ALB—and this continues to work dynamically even as the ALB scales or changes its internal IP addresses.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

buvo@LAPTOP-HJM98DG3:~/devops-lab-aws-alb-asg$ ./verify.sh
Your handle: my (the checks look only at ...-my)
PASS  no AWS keys in the repository
== The load balancer ==
PASS  an Application Load Balancer named clippy-alb-<handle> exists, internet-facing and active
PASS  it spans at least 2 availability zones
PASS  target group clippy-web-<handle>: HTTP port 80, health check on /healthz
PASS  health check is fast: interval 30s or less, unhealthy threshold 3 or less
PASS  a listener on port 80 forwards to the target group
== The Auto Scaling group ==
PASS  an Auto Scaling group clippy-web-<handle> exists
PASS  minimum 2, maximum 4 (and desired between them)
PASS  health check type is ELB (a server that fails /healthz is replaced, not just one that is powered off)
PASS  it is attached to the target group
PASS  its servers are spread over at least 2 availability zones
PASS  a target tracking policy on average CPU (target between 30 and 70)
PASS  servers are tagged lab=aws-alb-asg and student=<handle>, and require IMDSv2
== The security groups ==
PASS  the load balancer accepts port 80 from anywhere and nothing else
PASS  the servers accept port 80 ONLY from the load balancer's security group (not from the internet, not by CIDR)
== Use it ==
PASS  at least 2 targets are healthy
PASS  20 requests to the load balancer all answer 200
PASS  the answers come from at least 2 different servers (the version field shows the instance id)
PASS  the activity history shows a server terminated and a replacement launched (you killed one on purpose)

ALL CHECKS PASSED (19/19)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**
buvo@LAPTOP-HJM98DG3:~/devops-lab-aws-alb-asg$ ./verify-teardown.sh
Checking account 686699774218, region us-east-1, handle my
PASS  no Auto Scaling group clippy-web-my
PASS  no load balancer clippy-alb-my (it bills every hour)
PASS  no target group clippy-web-my
PASS  no launch template clippy-web-my
PASS  no running server tagged lab=aws-alb-asg for you
PASS  no security groups clippy-alb-my or clippy-web-my

TEARDOWN VERIFIED (6/6) in account 686699774218

