---
report_key: "workshopChapters"
report_language: "en"
report_fields: {"shortTitle": "Clean up Resources", "customTitle": "5.6. Clean up AWS Resources", "summary": "Current status: NOT YET EXECUTED — the full Multi-AZ environment remains live at https://d2typ9pphzk4as.cloudfront.net for live demo and evaluation. Below is the complete AWS Console & dependency-ordered AWS CLI teardown guide ready to execute immediately after final defense to bring daily AWS spend to $0.00.", "content": "Completed the 5-step full AWS teardown guide (AWS Console & dependency-ordered CLI from CloudFront/WAF down to core VPC) with a $0.00/day Billing checklist, ready to run after live defense.", "notes": "", "steps": [{"num": "Step 5.6.1", "title": "Disable & Delete Amazon CloudFront and AWS WAF (us-east-1)", "summary": "Start teardown from the outermost edge tier to cut off all inbound traffic (`CloudFront` → `Global AWS WAF`).", "bullets": ["**CloudFront Console:** Open **CloudFront → Distributions** → select `E3FNAGSNUILKRW` (`d2typ9pphzk4as.cloudfront.net`) → click **Disable**, wait until status reaches `Deployed (Disabled)` (~5–10 minutes), then click **Delete**.", "**AWS WAF Console:** Open **AWS WAF & Shield → Web ACLs** → switch region to **Global (CloudFront / `us-east-1`)** → select `medimind-edge-waf` → click **Delete**."], "code": "# EXECUTE ONLY AFTER LIVE DEMO & FINAL DEFENSE\n# 1. Disable & delete CloudFront Distribution E3FNAGSNUILKRW\naws cloudfront get-distribution-config --id E3FNAGSNUILKRW > /tmp/cf-raw.json\nETAG=$(jq -r '.ETag' /tmp/cf-raw.json)\njq '.DistributionConfig.Enabled = false | .DistributionConfig' /tmp/cf-raw.json > /tmp/cf-disabled.json\naws cloudfront update-distribution --id E3FNAGSNUILKRW --if-match \"$ETAG\" --distribution-config file:///tmp/cf-disabled.json\naws cloudfront wait distribution-deployed --id E3FNAGSNUILKRW\nETAG2=$(aws cloudfront get-distribution-config --id E3FNAGSNUILKRW --query 'ETag' --output text)\naws cloudfront delete-distribution --id E3FNAGSNUILKRW --if-match \"$ETAG2\"\n\n# 2. Delete AWS WAF Web ACL medimind-edge-waf (Global / us-east-1)\nWAF_INFO=$(aws wafv2 list-web-acls --scope CLOUDFRONT --region us-east-1 --query \"WebACLs[?Name=='medimind-edge-waf'] | [0]\")\nWAF_ID=$(echo \"$WAF_INFO\" | jq -r '.Id'); WAF_LOCK=$(echo \"$WAF_INFO\" | jq -r '.LockToken')\naws wafv2 delete-web-acl --name medimind-edge-waf --scope CLOUDFRONT --region us-east-1 --id \"$WAF_ID\" --lock-token \"$WAF_LOCK\"", "note": "CloudFront requires `Enabled = false` and full deployment propagation (~5–10 minutes) before `delete-distribution` succeeds."}, {"num": "Step 5.6.2", "title": "Delete Auto Scaling Group, Golden AMI, ALB & Amazon EFS (ap-southeast-1)", "summary": "Terminate the Multi-AZ compute tier (`2 × t3.small`), remove Launch Template/Golden AMI/Snapshot, delete ALB & Target Group, and remove both EFS Mount Targets before deleting the file system.", "bullets": ["**EC2 Auto Scaling & Launch Template:** Open **EC2 → Auto Scaling Groups** and delete `medimind-asg` (terminates both EC2 nodes & EBS volumes), then delete Launch Template `medimind-app-lt`.", "**Golden AMI & EBS Snapshot:** Open **EC2 → AMIs** → select `medimind-clinical-ami-v1` → **Deregister AMI**, then delete the associated snapshot under **EC2 → Snapshots** to stop snapshot storage charges.", "**ALB & Target Group:** Delete Load Balancer `medimind-alb` first, wait ~30 seconds, then delete Target Group `medimind-tg`.", "**Amazon EFS:** Open `medimind-shared-efs` → **Network** tab → delete both **Mount Targets** first, wait ~45 seconds, then delete the file system."], "code": "export AWS_REGION=ap-southeast-1\n# 1. Delete Auto Scaling Group (terminates both EC2 nodes) + Launch Template + Golden AMI\naws autoscaling delete-auto-scaling-group --region $AWS_REGION --auto-scaling-group-name medimind-asg --force-delete\naws ec2 delete-launch-template --region $AWS_REGION --launch-template-name medimind-app-lt\nAMI_ID=$(aws ec2 describe-images --owners self --region $AWS_REGION --filters \"Name=name,Values=medimind-clinical-ami-v1\" --query 'Images[0].ImageId' --output text)\nSNAP_IDS=$(aws ec2 describe-images --owners self --region $AWS_REGION --filters \"Name=name,Values=medimind-clinical-ami-v1\" --query 'Images[0].BlockDeviceMappings[*].Ebs.SnapshotId' --output text)\n[ \"$AMI_ID\" != \"None\" ] && aws ec2 deregister-image --region $AWS_REGION --image-id \"$AMI_ID\"\nfor SNAP in $SNAP_IDS; do [ \"$SNAP\" != \"None\" ] && aws ec2 delete-snapshot --region $AWS_REGION --snapshot-id \"$SNAP\"; done\n\n# 2. Delete Application Load Balancer & Target Group\nALB_ARN=$(aws elbv2 describe-load-balancers --names medimind-alb --region $AWS_REGION --query 'LoadBalancers[0].LoadBalancerArn' --output text)\nTG_ARN=$(aws elbv2 describe-target-groups --names medimind-tg --region $AWS_REGION --query 'TargetGroups[0].TargetGroupArn' --output text)\naws elbv2 delete-load-balancer --region $AWS_REGION --load-balancer-arn \"$ALB_ARN\"\nsleep 30\naws elbv2 delete-target-group --region $AWS_REGION --target-group-arn \"$TG_ARN\"\n\n# 3. Delete both EFS Mount Targets first, then delete Amazon EFS\nEFS_ID=$(aws efs describe-file-systems --region $AWS_REGION --query \"FileSystems[?Name=='medimind-shared-efs'].FileSystemId | [0]\" --output text)\nfor MT in $(aws efs describe-mount-targets --region $AWS_REGION --file-system-id \"$EFS_ID\" --query 'MountTargets[*].MountTargetId' --output text); do\n  aws efs delete-mount-target --region $AWS_REGION --mount-target-id \"$MT\"\ndone\nsleep 45\naws efs delete-file-system --region $AWS_REGION --file-system-id \"$EFS_ID\""}, {"num": "Step 5.6.3", "title": "Delete RDS PostgreSQL, 2 NAT Gateways & Release Elastic IPs", "summary": "Remove the highest hourly-cost resources in the stack (`medimind-pg-db`, both `NAT Gateways`, and both `Elastic IPs`).", "bullets": ["**Amazon RDS:** Open **RDS → Databases** → select `medimind-pg-db` → **Actions → Delete**, uncheck *Create final snapshot* and *Retain automated backups* → confirm `delete me`. Once deleted, remove `medimind-db-subnet-group` under **Subnet groups**.", "**NAT Gateways:** Open **VPC → NAT Gateways** and delete both NAT Gateways in `Public Subnet A` and `Public Subnet B`.", "**Elastic IPs (Critical):** Wait until both NAT Gateways reach `Deleted` status, then open **VPC → Elastic IPs** → select both released IPs → **Actions → Release Elastic IP addresses**."], "code": "export AWS_REGION=ap-southeast-1\n# 1. Delete RDS PostgreSQL & DB Subnet Group\naws rds delete-db-instance --region $AWS_REGION --db-instance-identifier medimind-pg-db --skip-final-snapshot --delete-automated-backups\naws rds wait db-instance-deleted --region $AWS_REGION --db-instance-identifier medimind-pg-db\naws rds delete-db-subnet-group --region $AWS_REGION --db-subnet-group-name medimind-db-subnet-group\n\n# 2. Delete both NAT Gateways & release Elastic IPs\nVPC_ID=$(aws ec2 describe-vpcs --region $AWS_REGION --filters \"Name=cidr,Values=10.0.0.0/16\" --query 'Vpcs[0].VpcId' --output text)\nEIP_ALLOCS=$(aws ec2 describe-nat-gateways --region $AWS_REGION --filter \"Name=vpc-id,Values=$VPC_ID\" \"Name=state,Values=available\" --query 'NatGateways[*].NatGatewayAddresses[*].AllocationId' --output text)\nfor NAT in $(aws ec2 describe-nat-gateways --region $AWS_REGION --filter \"Name=vpc-id,Values=$VPC_ID\" \"Name=state,Values=available\" --query 'NatGateways[*].NatGatewayId' --output text); do\n  aws ec2 delete-nat-gateway --region $AWS_REGION --nat-gateway-id \"$NAT\"\ndone\nsleep 60\nfor ALLOC in $EIP_ALLOCS; do\n  aws ec2 release-address --region $AWS_REGION --allocation-id \"$ALLOC\"\ndone", "note": "Deleting a NAT Gateway without releasing its **Elastic IP** leaves idle IPv4 billing active (`$0.005/hour/IP`)."}, {"num": "Step 5.6.4", "title": "Delete S3 Backup, ECR, CodeBuild, Secrets Manager, CloudWatch, IAM & VPC", "summary": "Clean up storage, secrets, observability, IAM, and finally the core `medimind-vpc` (`10.0.0.0/16`) in dependency order to prevent `DependencyViolation` errors.", "bullets": ["**Amazon S3:** Open `medimind-clinical-backup-<ACCOUNT_ID>` → click **Empty** (enable *Show versions* to purge all versions/delete markers) → click **Delete**.", "**ECR, CodeBuild & Secrets Manager:** Delete repository `medimind-clinical-ai`, project `medimind-docker-build`, and all 3 secrets (`medimind/app-db`, `medimind/auth-otp`, `medimind/ai-providers`).", "**CloudWatch, SNS & IAM:** Delete the 3 Alarms (`medimind-*`), Log Group `/medimind/clinical-api`, SNS Topic `medimind-ops-alerts`, and IAM Role `medimind-ec2-role` *(keep the `$20` AWS Budget as a standing safeguard)*.", "**Core VPC (`medimind-vpc`):** Delete in order: `S3 Gateway Endpoint` → custom `Security Groups` → custom `Route Tables` → **Detach & Delete Internet Gateway** → 6 `Subnets` → **Delete VPC `medimind-vpc`**."], "code": "export AWS_REGION=ap-southeast-1\nACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)\n\n# 1. Delete ECR, CodeBuild, 3 Secrets Manager secrets, CloudWatch Logs/Alarms & SNS Topic\naws ecr delete-repository --region $AWS_REGION --repository-name medimind-clinical-ai --force\naws codebuild delete-project --region $AWS_REGION --name medimind-docker-build\nfor SEC in medimind/app-db medimind/auth-otp medimind/ai-providers; do\n  aws secretsmanager delete-secret --region $AWS_REGION --secret-id \"$SEC\" --force-delete-without-recovery\ndone\nALARMS=$(aws cloudwatch describe-alarms --alarm-name-prefix medimind- --region $AWS_REGION --query 'MetricAlarms[*].AlarmName' --output text)\n[ -n \"$ALARMS\" ] && aws cloudwatch delete-alarms --region $AWS_REGION --alarm-names $ALARMS\naws logs delete-log-group --region $AWS_REGION --log-group-name /medimind/clinical-api\nSNS_ARN=$(aws sns list-topics --region $AWS_REGION --query \"Topics[?ends_with(TopicArn,':medimind-ops-alerts')].TopicArn | [0]\" --output text)\n[ \"$SNS_ARN\" != \"None\" ] && aws sns delete-topic --region $AWS_REGION --topic-arn \"$SNS_ARN\"\n\n# 2. Purge all Object Versions + Delete Markers & delete S3 Backup Bucket\nBUCKET=\"medimind-clinical-backup-$ACCOUNT_ID\"\naws s3api list-object-versions --bucket \"$BUCKET\" --output json | jq '{Objects: ((.Versions // []) + (.DeleteMarkers // []) | map({Key:.Key, VersionId:.VersionId})), Quiet: true}' > /tmp/s3-del.json\n[ \"$(jq '.Objects | length' /tmp/s3-del.json)\" -gt 0 ] && aws s3api delete-objects --bucket \"$BUCKET\" --delete file:///tmp/s3-del.json\naws s3api delete-bucket --bucket \"$BUCKET\" --region $AWS_REGION\n\n# 3. Delete IAM Instance Profile & IAM Role medimind-ec2-role\naws iam remove-role-from-instance-profile --instance-profile-name medimind-ec2-role --role-name medimind-ec2-role\naws iam delete-instance-profile --instance-profile-name medimind-ec2-role\naws iam delete-role-policy --role-name medimind-ec2-role --policy-name MediMindRuntimeAccess\naws iam detach-role-policy --role-name medimind-ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore\naws iam detach-role-policy --role-name medimind-ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly\naws iam delete-role --role-name medimind-ec2-role\n\n# 4. Delete S3 VPC Endpoint, Security Groups, Route Tables, IGW, 6 Subnets & Core VPC\nVPC_ID=$(aws ec2 describe-vpcs --region $AWS_REGION --filters \"Name=cidr,Values=10.0.0.0/16\" --query 'Vpcs[0].VpcId' --output text)\nfor VPCE in $(aws ec2 describe-vpc-endpoints --region $AWS_REGION --filters \"Name=vpc-id,Values=$VPC_ID\" --query 'VpcEndpoints[*].VpcEndpointId' --output text); do\n  aws ec2 delete-vpc-endpoints --region $AWS_REGION --vpc-endpoint-ids \"$VPCE\"\ndone\nfor SG in $(aws ec2 describe-security-groups --region $AWS_REGION --filters \"Name=vpc-id,Values=$VPC_ID\" --query \"SecurityGroups[?GroupName!='default'].GroupId\" --output text); do\n  aws ec2 revoke-security-group-ingress --region $AWS_REGION --group-id \"$SG\" --ip-permissions \"$(aws ec2 describe-security-groups --region $AWS_REGION --group-ids \"$SG\" --query 'SecurityGroups[0].IpPermissions' --output json)\" 2>/dev/null || true\ndone\nfor SG in $(aws ec2 describe-security-groups --region $AWS_REGION --filters \"Name=vpc-id,Values=$VPC_ID\" --query \"SecurityGroups[?GroupName!='default'].GroupId\" --output text); do\n  aws ec2 delete-security-group --region $AWS_REGION --group-id \"$SG\"\ndone\nfor RTB in $(aws ec2 describe-route-tables --region $AWS_REGION --filters \"Name=vpc-id,Values=$VPC_ID\" --query 'RouteTables[?!(Associations[?Main==`true`])].RouteTableId' --output text); do\n  for ASSOC in $(aws ec2 describe-route-tables --region $AWS_REGION --route-table-ids \"$RTB\" --query 'RouteTables[0].Associations[*].RouteTableAssociationId' --output text); do\n    aws ec2 disassociate-route-table --region $AWS_REGION --association-id \"$ASSOC\"\n  done\n  aws ec2 delete-route-table --region $AWS_REGION --route-table-id \"$RTB\"\ndone\nfor IGW in $(aws ec2 describe-internet-gateways --region $AWS_REGION --filters \"Name=attachment.vpc-id,Values=$VPC_ID\" --query 'InternetGateways[*].InternetGatewayId' --output text); do\n  aws ec2 detach-internet-gateway --region $AWS_REGION --internet-gateway-id \"$IGW\" --vpc-id \"$VPC_ID\"\n  aws ec2 delete-internet-gateway --region $AWS_REGION --internet-gateway-id \"$IGW\"\ndone\nfor SUB in $(aws ec2 describe-subnets --region $AWS_REGION --filters \"Name=vpc-id,Values=$VPC_ID\" --query 'Subnets[*].SubnetId' --output text); do\n  aws ec2 delete-subnet --region $AWS_REGION --subnet-id \"$SUB\"\ndone\naws ec2 delete-vpc --region $AWS_REGION --vpc-id \"$VPC_ID\""}, {"num": "Step 5.6.5", "title": "Post-Teardown Zero-Cost Verification Checklist ($0.00/day — Planned After Defense)", "summary": "After executing Steps `5.6.1` – `5.6.4` post-defense and waiting 24 hours, verify all 5 items below in AWS Console to confirm daily recurring charges return to `$0.00/day`:", "table": {"headers": ["Service to Verify", "Expected Post-Teardown State"], "rows": [["EC2 Instances, EBS Volumes & Snapshots", "`0 running`, `0 unattached volumes`, `0 custom snapshots`"], ["NAT Gateways & Elastic IPs", "`0 available NAT Gateways`, `0 allocated Elastic IPs`"], ["RDS Databases & Amazon EFS", "`0 DB instances`, `0 EFS file systems`"], ["CloudFront & AWS WAF (`us-east-1`)", "`0 distributions`, `0 Web ACLs`"], ["AWS Billing & Cost Explorer (after 24h)", "New daily spend drops to **`$0.00 / day`**"]]}}]}
report_index: 5
report_shared: {"code": "5.6"}
title: "Clean up Resources"
date: "2026-11-28"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# 5.6. Clean up AWS Resources

> **Current status:** ⏳ **Pending execution** — the full Multi-AZ environment remains live at `https://d2typ9pphzk4as.cloudfront.net` for live demo and evaluation. The AWS Console & dependency-ordered CLI teardown guide below is prepared and ready to execute immediately after final defense.

## Step 5.6.1 — Disable & Delete Amazon CloudFront and AWS WAF (`us-east-1`)

Start teardown from the outermost edge tier to cut off all inbound traffic (`CloudFront` → `Global AWS WAF`).

- **CloudFront Console:** Open **CloudFront → Distributions** → select `E3FNAGSNUILKRW` (`d2typ9pphzk4as.cloudfront.net`) → click **Disable**, wait until status reaches `Deployed (Disabled)` (~5–10 minutes), then click **Delete**.
- **AWS WAF Console:** Open **AWS WAF & Shield → Web ACLs** → switch region to **Global (CloudFront / `us-east-1`)** → select `medimind-edge-waf` → click **Delete**.

```bash
# EXECUTE ONLY AFTER LIVE DEMO & FINAL DEFENSE
# 1. Disable & delete CloudFront Distribution E3FNAGSNUILKRW
aws cloudfront get-distribution-config --id E3FNAGSNUILKRW > /tmp/cf-raw.json
ETAG=$(jq -r '.ETag' /tmp/cf-raw.json)
jq '.DistributionConfig.Enabled = false | .DistributionConfig' /tmp/cf-raw.json > /tmp/cf-disabled.json
aws cloudfront update-distribution --id E3FNAGSNUILKRW --if-match "$ETAG" --distribution-config file:///tmp/cf-disabled.json
aws cloudfront wait distribution-deployed --id E3FNAGSNUILKRW
ETAG2=$(aws cloudfront get-distribution-config --id E3FNAGSNUILKRW --query 'ETag' --output text)
aws cloudfront delete-distribution --id E3FNAGSNUILKRW --if-match "$ETAG2"

# 2. Delete AWS WAF Web ACL medimind-edge-waf (Global / us-east-1)
WAF_INFO=$(aws wafv2 list-web-acls --scope CLOUDFRONT --region us-east-1 --query "WebACLs[?Name=='medimind-edge-waf'] | [0]")
WAF_ID=$(echo "$WAF_INFO" | jq -r '.Id'); WAF_LOCK=$(echo "$WAF_INFO" | jq -r '.LockToken')
aws wafv2 delete-web-acl --name medimind-edge-waf --scope CLOUDFRONT --region us-east-1 --id "$WAF_ID" --lock-token "$WAF_LOCK"
```

> **Note:** CloudFront requires `Enabled = false` and full deployment propagation (~5–10 minutes) before `delete-distribution` succeeds.

## Step 5.6.2 — Delete Auto Scaling Group, Golden AMI, ALB & Amazon EFS (`ap-southeast-1`)

Terminate the Multi-AZ compute tier (`2 × t3.small`), remove Launch Template/Golden AMI/Snapshot, delete ALB & Target Group, and remove both EFS Mount Targets before deleting the file system.

- **EC2 Auto Scaling & Launch Template:** Open **EC2 → Auto Scaling Groups** and delete `medimind-asg` (terminates both EC2 nodes & EBS volumes), then delete Launch Template `medimind-app-lt`.
- **Golden AMI & EBS Snapshot:** Open **EC2 → AMIs** → select `medimind-clinical-ami-v1` → **Deregister AMI**, then delete the associated snapshot under **EC2 → Snapshots** to stop snapshot storage charges.
- **ALB & Target Group:** Delete Load Balancer `medimind-alb` first, wait ~30 seconds, then delete Target Group `medimind-tg`.
- **Amazon EFS:** Open `medimind-shared-efs` → **Network** tab → delete both **Mount Targets** first, wait ~45 seconds, then delete the file system.

```bash
export AWS_REGION=ap-southeast-1
# 1. Delete Auto Scaling Group (terminates both EC2 nodes) + Launch Template + Golden AMI & EBS Snapshot
aws autoscaling delete-auto-scaling-group --region $AWS_REGION --auto-scaling-group-name medimind-asg --force-delete
aws ec2 delete-launch-template --region $AWS_REGION --launch-template-name medimind-app-lt
AMI_ID=$(aws ec2 describe-images --owners self --region $AWS_REGION --filters "Name=name,Values=medimind-clinical-ami-v1" --query 'Images[0].ImageId' --output text)
SNAP_IDS=$(aws ec2 describe-images --owners self --region $AWS_REGION --filters "Name=name,Values=medimind-clinical-ami-v1" --query 'Images[0].BlockDeviceMappings[*].Ebs.SnapshotId' --output text)
[ "$AMI_ID" != "None" ] && aws ec2 deregister-image --region $AWS_REGION --image-id "$AMI_ID"
for SNAP in $SNAP_IDS; do [ "$SNAP" != "None" ] && aws ec2 delete-snapshot --region $AWS_REGION --snapshot-id "$SNAP"; done

# 2. Delete Application Load Balancer & Target Group
ALB_ARN=$(aws elbv2 describe-load-balancers --names medimind-alb --region $AWS_REGION --query 'LoadBalancers[0].LoadBalancerArn' --output text)
TG_ARN=$(aws elbv2 describe-target-groups --names medimind-tg --region $AWS_REGION --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 delete-load-balancer --region $AWS_REGION --load-balancer-arn "$ALB_ARN"
sleep 30
aws elbv2 delete-target-group --region $AWS_REGION --target-group-arn "$TG_ARN"

# 3. Delete both EFS Mount Targets first, then delete Amazon EFS
EFS_ID=$(aws efs describe-file-systems --region $AWS_REGION --query "FileSystems[?Name=='medimind-shared-efs'].FileSystemId | [0]" --output text)
for MT in $(aws efs describe-mount-targets --region $AWS_REGION --file-system-id "$EFS_ID" --query 'MountTargets[*].MountTargetId' --output text); do
  aws efs delete-mount-target --region $AWS_REGION --mount-target-id "$MT"
done
sleep 45
aws efs delete-file-system --region $AWS_REGION --file-system-id "$EFS_ID"
```

## Step 5.6.3 — Delete RDS PostgreSQL, 2 NAT Gateways & Release Elastic IPs

Remove the highest hourly-cost resources in the stack (`medimind-pg-db`, both `NAT Gateways`, and both `Elastic IPs`).

- **Amazon RDS:** Open **RDS → Databases** → select `medimind-pg-db` → **Actions → Delete**, uncheck *Create final snapshot* and *Retain automated backups* → confirm `delete me`. Once deleted, remove `medimind-db-subnet-group` under **Subnet groups**.
- **NAT Gateways:** Open **VPC → NAT Gateways** and delete both NAT Gateways in `Public Subnet A` and `Public Subnet B`.
- **Elastic IPs (Critical):** Wait until both NAT Gateways reach `Deleted` status, then open **VPC → Elastic IPs** → select both released IPs → **Actions → Release Elastic IP addresses**.

```bash
export AWS_REGION=ap-southeast-1
# 1. Delete RDS PostgreSQL & DB Subnet Group
aws rds delete-db-instance --region $AWS_REGION --db-instance-identifier medimind-pg-db --skip-final-snapshot --delete-automated-backups
aws rds wait db-instance-deleted --region $AWS_REGION --db-instance-identifier medimind-pg-db
aws rds delete-db-subnet-group --region $AWS_REGION --db-subnet-group-name medimind-db-subnet-group

# 2. Delete both NAT Gateways & release Elastic IPs
VPC_ID=$(aws ec2 describe-vpcs --region $AWS_REGION --filters "Name=cidr,Values=10.0.0.0/16" --query 'Vpcs[0].VpcId' --output text)
EIP_ALLOCS=$(aws ec2 describe-nat-gateways --region $AWS_REGION --filter "Name=vpc-id,Values=$VPC_ID" "Name=state,Values=available" --query 'NatGateways[*].NatGatewayAddresses[*].AllocationId' --output text)
for NAT in $(aws ec2 describe-nat-gateways --region $AWS_REGION --filter "Name=vpc-id,Values=$VPC_ID" "Name=state,Values=available" --query 'NatGateways[*].NatGatewayId' --output text); do
  aws ec2 delete-nat-gateway --region $AWS_REGION --nat-gateway-id "$NAT"
done
sleep 60
for ALLOC in $EIP_ALLOCS; do
  aws ec2 release-address --region $AWS_REGION --allocation-id "$ALLOC"
done
```

> **Note:** Deleting a NAT Gateway without releasing its **Elastic IP** leaves idle IPv4 billing active (`$0.005/hour/IP`).

## Step 5.6.4 — Delete S3 Backup, ECR, CodeBuild, Secrets Manager, CloudWatch, IAM & VPC

Clean up storage, secrets, observability, IAM, and finally the core `medimind-vpc` (`10.0.0.0/16`) in dependency order to prevent `DependencyViolation` errors.

- **Amazon S3:** Open `medimind-clinical-backup-<ACCOUNT_ID>` → click **Empty** (enable *Show versions* to purge all versions/delete markers) → click **Delete**.
- **ECR, CodeBuild & Secrets Manager:** Delete repository `medimind-clinical-ai`, project `medimind-docker-build`, and all 3 secrets (`medimind/app-db`, `medimind/auth-otp`, `medimind/ai-providers`).
- **CloudWatch, SNS & IAM:** Delete the 3 Alarms (`medimind-*`), Log Group `/medimind/clinical-api`, SNS Topic `medimind-ops-alerts`, and IAM Role `medimind-ec2-role` *(keep the `$20` AWS Budget as a standing safeguard)*.
- **Core VPC (`medimind-vpc`):** Delete in order: `S3 Gateway Endpoint` → custom `Security Groups` → custom `Route Tables` → **Detach & Delete Internet Gateway** → 6 `Subnets` → **Delete VPC `medimind-vpc`**.

```bash
export AWS_REGION=ap-southeast-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# 1. Delete ECR, CodeBuild, 3 Secrets Manager secrets, CloudWatch Logs/Alarms & SNS Topic
aws ecr delete-repository --region $AWS_REGION --repository-name medimind-clinical-ai --force
aws codebuild delete-project --region $AWS_REGION --name medimind-docker-build
for SEC in medimind/app-db medimind/auth-otp medimind/ai-providers; do
  aws secretsmanager delete-secret --region $AWS_REGION --secret-id "$SEC" --force-delete-without-recovery
done
ALARMS=$(aws cloudwatch describe-alarms --alarm-name-prefix medimind- --region $AWS_REGION --query 'MetricAlarms[*].AlarmName' --output text)
[ -n "$ALARMS" ] && aws cloudwatch delete-alarms --region $AWS_REGION --alarm-names $ALARMS
aws logs delete-log-group --region $AWS_REGION --log-group-name /medimind/clinical-api
SNS_ARN=$(aws sns list-topics --region $AWS_REGION --query "Topics[?ends_with(TopicArn,':medimind-ops-alerts')].TopicArn | [0]" --output text)
[ "$SNS_ARN" != "None" ] && aws sns delete-topic --region $AWS_REGION --topic-arn "$SNS_ARN"

# 2. Purge all Object Versions + Delete Markers & delete S3 Backup Bucket
BUCKET="medimind-clinical-backup-$ACCOUNT_ID"
aws s3api list-object-versions --bucket "$BUCKET" --output json | jq '{Objects: ((.Versions // []) + (.DeleteMarkers // []) | map({Key:.Key, VersionId:.VersionId})), Quiet: true}' > /tmp/s3-del.json
[ "$(jq '.Objects | length' /tmp/s3-del.json)" -gt 0 ] && aws s3api delete-objects --bucket "$BUCKET" --delete file:///tmp/s3-del.json
aws s3api delete-bucket --bucket "$BUCKET" --region $AWS_REGION

# 3. Delete IAM Instance Profile & IAM Role medimind-ec2-role
aws iam remove-role-from-instance-profile --instance-profile-name medimind-ec2-role --role-name medimind-ec2-role
aws iam delete-instance-profile --instance-profile-name medimind-ec2-role
aws iam delete-role-policy --role-name medimind-ec2-role --policy-name MediMindRuntimeAccess
aws iam detach-role-policy --role-name medimind-ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam detach-role-policy --role-name medimind-ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
aws iam delete-role --role-name medimind-ec2-role

# 4. Delete S3 VPC Endpoint, Security Groups, Route Tables, IGW, 6 Subnets & Core VPC
VPC_ID=$(aws ec2 describe-vpcs --region $AWS_REGION --filters "Name=cidr,Values=10.0.0.0/16" --query 'Vpcs[0].VpcId' --output text)
for VPCE in $(aws ec2 describe-vpc-endpoints --region $AWS_REGION --filters "Name=vpc-id,Values=$VPC_ID" --query 'VpcEndpoints[*].VpcEndpointId' --output text); do
  aws ec2 delete-vpc-endpoints --region $AWS_REGION --vpc-endpoint-ids "$VPCE"
done
for SG in $(aws ec2 describe-security-groups --region $AWS_REGION --filters "Name=vpc-id,Values=$VPC_ID" --query "SecurityGroups[?GroupName!='default'].GroupId" --output text); do
  aws ec2 revoke-security-group-ingress --region $AWS_REGION --group-id "$SG" --ip-permissions "$(aws ec2 describe-security-groups --region $AWS_REGION --group-ids "$SG" --query 'SecurityGroups[0].IpPermissions' --output json)" 2>/dev/null || true
done
for SG in $(aws ec2 describe-security-groups --region $AWS_REGION --filters "Name=vpc-id,Values=$VPC_ID" --query "SecurityGroups[?GroupName!='default'].GroupId" --output text); do
  aws ec2 delete-security-group --region $AWS_REGION --group-id "$SG"
done
for RTB in $(aws ec2 describe-route-tables --region $AWS_REGION --filters "Name=vpc-id,Values=$VPC_ID" --query 'RouteTables[?!(Associations[?Main==`true`])].RouteTableId' --output text); do
  for ASSOC in $(aws ec2 describe-route-tables --region $AWS_REGION --route-table-ids "$RTB" --query 'RouteTables[0].Associations[*].RouteTableAssociationId' --output text); do
    aws ec2 disassociate-route-table --region $AWS_REGION --association-id "$ASSOC"
  done
  aws ec2 delete-route-table --region $AWS_REGION --route-table-id "$RTB"
done
for IGW in $(aws ec2 describe-internet-gateways --region $AWS_REGION --filters "Name=attachment.vpc-id,Values=$VPC_ID" --query 'InternetGateways[*].InternetGatewayId' --output text); do
  aws ec2 detach-internet-gateway --region $AWS_REGION --internet-gateway-id "$IGW" --vpc-id "$VPC_ID"
  aws ec2 delete-internet-gateway --region $AWS_REGION --internet-gateway-id "$IGW"
done
for SUB in $(aws ec2 describe-subnets --region $AWS_REGION --filters "Name=vpc-id,Values=$VPC_ID" --query 'Subnets[*].SubnetId' --output text); do
  aws ec2 delete-subnet --region $AWS_REGION --subnet-id "$SUB"
done
aws ec2 delete-vpc --region $AWS_REGION --vpc-id "$VPC_ID"
```

## Step 5.6.5 — Post-Teardown Zero-Cost Verification Checklist (`$0.00/day`)

After executing Steps `5.6.1` – `5.6.4` post-defense and waiting 24 hours, verify all 5 items below in AWS Console to confirm daily recurring charges return to `$0.00/day`:

| Service to Verify | Expected Post-Teardown State |
| --- | --- |
| EC2 Instances, EBS Volumes & Snapshots | `0 running`, `0 unattached volumes`, `0 custom snapshots` |
| NAT Gateways & Elastic IPs | `0 available NAT Gateways`, `0 allocated Elastic IPs` |
| RDS Databases & Amazon EFS | `0 DB instances`, `0 EFS file systems` |
| CloudFront & AWS WAF (`us-east-1`) | `0 distributions`, `0 Web ACLs` |
| AWS Billing & Cost Explorer (after 24h) | New daily spend drops to **`$0.00 / day`** |
