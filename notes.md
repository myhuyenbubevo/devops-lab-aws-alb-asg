#Notes: devops-lab-aws-alb-asg

#Part0
- Predict (10 Requests): Alternating instance IDs (Round Robin load balancing between the two servers).
- Think (Private Subnets): Private servers without public IPs need a **NAT Gateway** in a public subnet to download packages from the internet. Cost: hourly charge (~$0.045/h) plus data processing per GB.

## Part 1 - Security Groups (Predict & Think)
- **Direct IP curl (`http://<server-ip>`):** Fails / times out. The server security group (`clippy-web-my`) only allows inbound port 80 from the ALB security group (`clippy-alb-my`), blocking direct internet access even though the instance has a public IP.

## Part 2 - Launch Template & Target Group (Think)
- **`/healthz` vs `/readyz`:** `/healthz` only checks if the app process is alive (returns 200 even if DB is down). `/readyz` checks external dependencies like DB/Redis (returns 503 if DB is down). A load balancer should normally use `/readyz` so it stops routing traffic to instances that cannot serve requests properly.

## Part 4 - Auto Scaling Group (Think & Observations)
- **Grace period 120s vs 300s:** Installing Clippy takes ~3–4 minutes. With a 120s grace period and `ELB` health checks, the ALB marks the server unhealthy before installation finishes, causing the ASG to terminate and relaunch it in an endless loop.
- **Observation:** `curl http://$DNS/healthz` alternates between both instance IDs. Direct curl to the instance's public IP times out.

## Part 5 - Kill a Server on Purpose
- **Prediction:** Errors will appear for ~10–20 seconds (2 failed health checks × 10s interval) until the ALB drains the dead instance. First error code will likely be `502` (Bad Gateway).
- **Timeline (fill in during test):**
  - Server terminated at: `HH:MM:SS`
  - First error at: `HH:MM:SS`
  - Last error at: `HH:MM:SS`
  - Replacement healthy at: `HH:MM:SS`
- **Think:** Errors occur during the `interval × unhealthy threshold` window (`10s × 2 = 20s`). Reducing the interval (e.g., to 5s) shrinks this window, at the cost of higher health-check traffic/load and a higher risk of false positives under heavy CPU load.

Question 3

[
    [
        "clippy-web-my",
        "sg-0e98092a540894528",
        [
            {
                "IpProtocol": "tcp",
                "FromPort": 80,
                "ToPort": 80,
                "UserIdGroupPairs": [
                    {
                        "UserId": "686699774218",
                        "GroupId": "sg-0ad6a685eea8a5384"
                    }
                ],
                "IpRanges": [],
                "Ipv6Ranges": [],
                "PrefixListIds": []
            }
        ]
    ],
    [
        "clippy-alb-my",
        "sg-0ad6a685eea8a5384",
        [
            {
                "IpProtocol": "tcp",
                "FromPort": 80,
                "ToPort": 80,
                "UserIdGroupPairs": [],
                "IpRanges": [
                    {
                        "CidrIp": "0.0.0.0/0"
                    }
                ],
                "Ipv6Ranges": [],
                "PrefixListIds": []
            }
        ]
    ]
]
