Hi, I was checking the AWS console and saw that our Bitbucket instances use very little CPU. The sandbox is also short on memory.

| | BB Sandbox (Training) | BB Dev Node1 + Node2 (DEV-EAT) |
|---|---|---|
| Now | c4.4xlarge, 16 vCPU / 30 GB (old gen) | c5.9xlarge, 36 vCPU / 72 GB each |
| CPU max in 12 months | 27% (4 to 5 vCPU) | 4.5% (less than 2 vCPU) |
| Memory | 24 GB used, 4.7 GB free, no swap | 24 GB used, 43 GB free |
| Change to | r7i.2xlarge, 8 vCPU / 64 GB | r7i.2xlarge, 8 vCPU / 64 GB each |
| Cost per year | $7.0K, would be $4.6K | $26.8K, would be $9.3K |
| We save | $2.3K | $17.5K |

So around $20K a year for these three (24x7, on-demand Linux price). The sandbox also gets double the RAM, which means less reading from disk.

In total the two accounts have 37 instances and we pay about $360K a year. If we check all of them the same way, I think we can save close to $100K a year. I'd look at the dev ES and NFS nodes next, since they're also c5.9xlarge.

I also couldn't see memory in CloudWatch because the CloudWatch agent and the SSM agent aren't installed on the sandbox. Was there a reason for that, or can we add the CloudWatch agent the standard CloudX way?
