---
report_key: "workshopChapters"
report_language: "vi"
report_fields: {"shortTitle": "Dọn dẹp tài nguyên", "customTitle": "5.6. Dọn dẹp tài nguyên AWS (Clean up Resources)", "summary": "Trạng thái hiện tại: CHƯA THỰC HIỆN XÓA — toàn bộ hạ tầng Multi-AZ vẫn đang duy trì chạy live tại https://d2typ9pphzk4as.cloudfront.net để phục vụ demo và nghiệm thu. Dưới đây là hướng dẫn đầy đủ thao tác AWS Console & lệnh AWS CLI theo đúng thứ tự phụ thuộc để dọn sạch 100% tài nguyên (đưa chi phí về $0.00/ngày) ngay sau khi hoàn tất bảo vệ.", "content": "Đã hoàn thiện hướng dẫn 5 bước dọn dẹp 100% tài nguyên AWS (Console & CLI theo đúng thứ tự phụ thuộc từ CloudFront/WAF đến VPC lõi) kèm bảng đối soát Billing $0.00/ngày, sẵn sàng thực thi sau khi kết thúc bảo vệ live.", "notes": "", "steps": [{"num": "Bước 5.6.1", "title": "Vô hiệu hóa & Xóa Amazon CloudFront và AWS WAF (us-east-1)", "summary": "Bắt đầu dọn dẹp từ lớp biên ngoài cùng để ngắt toàn bộ lưu lượng truy cập vào hạ tầng (`CloudFront` → `AWS WAF Global`).", "bullets": ["**CloudFront Console:** Mở **CloudFront → Distributions** → chọn `E3FNAGSNUILKRW` (`d2typ9pphzk4as.cloudfront.net`) → bấm **Disable**, chờ trạng thái chuyển sang `Deployed (Disabled)` (~5–10 phút) rồi bấm **Delete**.", "**AWS WAF Console:** Mở **AWS WAF & Shield → Web ACLs** → chọn vùng **Global (CloudFront / `us-east-1`)** → chọn `medimind-edge-waf` → bấm **Delete**."], "code": "# CHỈ CHẠY SAU KHI HOÀN TẤT BẢO VỆ & DEMO LIVE\n# 1. Disable & xóa CloudFront Distribution E3FNAGSNUILKRW\naws cloudfront get-distribution-config --id E3FNAGSNUILKRW > /tmp/cf-raw.json\nETAG=$(jq -r '.ETag' /tmp/cf-raw.json)\njq '.DistributionConfig.Enabled = false | .DistributionConfig' /tmp/cf-raw.json > /tmp/cf-disabled.json\naws cloudfront update-distribution --id E3FNAGSNUILKRW --if-match \"$ETAG\" --distribution-config file:///tmp/cf-disabled.json\naws cloudfront wait distribution-deployed --id E3FNAGSNUILKRW\nETAG2=$(aws cloudfront get-distribution-config --id E3FNAGSNUILKRW --query 'ETag' --output text)\naws cloudfront delete-distribution --id E3FNAGSNUILKRW --if-match \"$ETAG2\"\n\n# 2. Xóa AWS WAF Web ACL medimind-edge-waf (Global / us-east-1)\nWAF_INFO=$(aws wafv2 list-web-acls --scope CLOUDFRONT --region us-east-1 --query \"WebACLs[?Name=='medimind-edge-waf'] | [0]\")\nWAF_ID=$(echo \"$WAF_INFO\" | jq -r '.Id'); WAF_LOCK=$(echo \"$WAF_INFO\" | jq -r '.LockToken')\naws wafv2 delete-web-acl --name medimind-edge-waf --scope CLOUDFRONT --region us-east-1 --id \"$WAF_ID\" --lock-token \"$WAF_LOCK\"", "note": "CloudFront bắt buộc phải chuyển `Enabled = false` và chờ triển khai xong (~5–10 phút) trước khi cho phép `delete-distribution`."}, {"num": "Bước 5.6.2", "title": "Xóa Auto Scaling Group, Golden AMI, ALB & Amazon EFS (ap-southeast-1)", "summary": "Chấm dứt toàn bộ tầng tính toán Multi-AZ (`2 × t3.small`), gỡ Launch Template/Golden AMI/Snapshot, xóa ALB & Target Group và gỡ 2 EFS Mount Targets trước khi xóa file system.", "bullets": ["**EC2 Auto Scaling & Launch Template:** Vào **EC2 → Auto Scaling Groups** xóa `medimind-asg` (tự chấm dứt 2 EC2 & EBS) → xóa Launch Template `medimind-app-lt`.", "**Golden AMI & EBS Snapshot:** Vào **EC2 → AMIs** chọn `medimind-clinical-ami-v1` → **Deregister AMI**, sau đó sang mục **Snapshots** xóa Snapshot đi kèm để tránh phí lưu trữ.", "**ALB & Target Group:** Xóa Load Balancer `medimind-alb` trước, chờ ~30 giây rồi xóa Target Group `medimind-tg`.", "**Amazon EFS:** Mở `medimind-shared-efs` → tab **Network** xóa cả **2 Mount Targets** trước, chờ ~45 giây rồi mới bấm **Delete** file system."], "code": "export AWS_REGION=ap-southeast-1\n# 1. Xóa Auto Scaling Group (chấm dứt 2 EC2 & EBS) + Launch Template + Golden AMI\naws autoscaling delete-auto-scaling-group --region $AWS_REGION --auto-scaling-group-name medimind-asg --force-delete\naws ec2 delete-launch-template --region $AWS_REGION --launch-template-name medimind-app-lt\nAMI_ID=$(aws ec2 describe-images --owners self --region $AWS_REGION --filters \"Name=name,Values=medimind-clinical-ami-v1\" --query 'Images[0].ImageId' --output text)\nSNAP_IDS=$(aws ec2 describe-images --owners self --region $AWS_REGION --filters \"Name=name,Values=medimind-clinical-ami-v1\" --query 'Images[0].BlockDeviceMappings[*].Ebs.SnapshotId' --output text)\n[ \"$AMI_ID\" != \"None\" ] && aws ec2 deregister-image --region $AWS_REGION --image-id \"$AMI_ID\"\nfor SNAP in $SNAP_IDS; do [ \"$SNAP\" != \"None\" ] && aws ec2 delete-snapshot --region $AWS_REGION --snapshot-id \"$SNAP\"; done\n\n# 2. Xóa Application Load Balancer & Target Group\nALB_ARN=$(aws elbv2 describe-load-balancers --names medimind-alb --region $AWS_REGION --query 'LoadBalancers[0].LoadBalancerArn' --output text)\nTG_ARN=$(aws elbv2 describe-target-groups --names medimind-tg --region $AWS_REGION --query 'TargetGroups[0].TargetGroupArn' --output text)\naws elbv2 delete-load-balancer --region $AWS_REGION --load-balancer-arn \"$ALB_ARN\"\nsleep 30\naws elbv2 delete-target-group --region $AWS_REGION --target-group-arn \"$TG_ARN\"\n\n# 3. Xóa 2 EFS Mount Targets trước rồi xóa Amazon EFS\nEFS_ID=$(aws efs describe-file-systems --region $AWS_REGION --query \"FileSystems[?Name=='medimind-shared-efs'].FileSystemId | [0]\" --output text)\nfor MT in $(aws efs describe-mount-targets --region $AWS_REGION --file-system-id \"$EFS_ID\" --query 'MountTargets[*].MountTargetId' --output text); do\n  aws efs delete-mount-target --region $AWS_REGION --mount-target-id \"$MT\"\ndone\nsleep 45\naws efs delete-file-system --region $AWS_REGION --file-system-id \"$EFS_ID\""}, {"num": "Bước 5.6.3", "title": "Xóa RDS PostgreSQL, 2 NAT Gateways & Giải phóng Elastic IPs", "summary": "Dọn sạch nhóm tài nguyên tính phí theo giờ lớn nhất trong kiến trúc (`medimind-pg-db`, `2 NAT Gateways` và `2 Elastic IPs`).", "bullets": ["**Amazon RDS:** Vào **RDS → Databases** chọn `medimind-pg-db` → **Actions → Delete**, bỏ tick *Create final snapshot* & *Retain automated backups* → xác nhận `delete me`. Xóa xong vào **Subnet groups** xóa `medimind-db-subnet-group`.", "**NAT Gateways:** Vào **VPC → NAT Gateways** xóa cả **2 NAT Gateways** ở `Public Subnet A` và `Public Subnet B`.", "**Elastic IPs (Rất quan trọng):** Đợi 2 NAT Gateways chuyển sang trạng thái `Deleted`, sau đó vào **VPC → Elastic IPs** chọn 2 IP vừa nhả ra → **Actions → Release Elastic IP addresses**."], "code": "export AWS_REGION=ap-southeast-1\n# 1. Xóa RDS PostgreSQL & DB Subnet Group\naws rds delete-db-instance --region $AWS_REGION --db-instance-identifier medimind-pg-db --skip-final-snapshot --delete-automated-backups\naws rds wait db-instance-deleted --region $AWS_REGION --db-instance-identifier medimind-pg-db\naws rds delete-db-subnet-group --region $AWS_REGION --db-subnet-group-name medimind-db-subnet-group\n\n# 2. Xóa 2 NAT Gateways & giải phóng Elastic IPs\nVPC_ID=$(aws ec2 describe-vpcs --region $AWS_REGION --filters \"Name=cidr,Values=10.0.0.0/16\" --query 'Vpcs[0].VpcId' --output text)\nEIP_ALLOCS=$(aws ec2 describe-nat-gateways --region $AWS_REGION --filter \"Name=vpc-id,Values=$VPC_ID\" \"Name=state,Values=available\" --query 'NatGateways[*].NatGatewayAddresses[*].AllocationId' --output text)\nfor NAT in $(aws ec2 describe-nat-gateways --region $AWS_REGION --filter \"Name=vpc-id,Values=$VPC_ID\" \"Name=state,Values=available\" --query 'NatGateways[*].NatGatewayId' --output text); do\n  aws ec2 delete-nat-gateway --region $AWS_REGION --nat-gateway-id \"$NAT\"\ndone\nsleep 60\nfor ALLOC in $EIP_ALLOCS; do\n  aws ec2 release-address --region $AWS_REGION --allocation-id \"$ALLOC\"\ndone", "note": "Nếu chỉ xóa NAT Gateway mà quên **Release Elastic IP**, AWS vẫn tính phí IPv4 nhàn rỗi (`$0.005/giờ/IP`)."}, {"num": "Bước 5.6.4", "title": "Xóa S3 Backup, ECR, CodeBuild, Secrets Manager, CloudWatch, IAM & VPC", "summary": "Dọn triệt để các dịch vụ lưu trữ, bí mật, giám sát và tầng mạng lõi `medimind-vpc` (`10.0.0.0/16`) ở bước cuối cùng để không dính lỗi `DependencyViolation`.", "bullets": ["**Amazon S3:** Mở bucket `medimind-clinical-backup-<ACCOUNT_ID>` → bấm **Empty** (bật *Show versions* nếu có Versioning) → bấm **Delete**.", "**ECR, CodeBuild & Secrets Manager:** Xóa kho `medimind-clinical-ai`, project `medimind-docker-build` và 3 secrets (`medimind/app-db`, `medimind/auth-otp`, `medimind/ai-providers`).", "**CloudWatch, SNS & IAM:** Xóa 3 Alarms (`medimind-*`), Log Group `/medimind/clinical-api`, SNS Topic `medimind-ops-alerts` và IAM Role `medimind-ec2-role` *(nên giữ lại AWS Budget `$20` làm chuông cảnh báo an toàn)*.", "**VPC lõi (`medimind-vpc`):** Xóa theo đúng thứ tự: `S3 Gateway Endpoint` → `Security Groups` tùy chỉnh → `Route Tables` tùy chỉnh → **Detach & Delete Internet Gateway** → 6 `Subnets` → **Delete VPC `medimind-vpc`**."], "code": "export AWS_REGION=ap-southeast-1\nACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)\n\n# 1. Xóa ECR, CodeBuild, 3 Secrets Manager, CloudWatch Logs/Alarms & SNS Topic\naws ecr delete-repository --region $AWS_REGION --repository-name medimind-clinical-ai --force\naws codebuild delete-project --region $AWS_REGION --name medimind-docker-build\nfor SEC in medimind/app-db medimind/auth-otp medimind/ai-providers; do\n  aws secretsmanager delete-secret --region $AWS_REGION --secret-id \"$SEC\" --force-delete-without-recovery\ndone\nALARMS=$(aws cloudwatch describe-alarms --alarm-name-prefix medimind- --region $AWS_REGION --query 'MetricAlarms[*].AlarmName' --output text)\n[ -n \"$ALARMS\" ] && aws cloudwatch delete-alarms --region $AWS_REGION --alarm-names $ALARMS\naws logs delete-log-group --region $AWS_REGION --log-group-name /medimind/clinical-api\nSNS_ARN=$(aws sns list-topics --region $AWS_REGION --query \"Topics[?ends_with(TopicArn,':medimind-ops-alerts')].TopicArn | [0]\" --output text)\n[ \"$SNS_ARN\" != \"None\" ] && aws sns delete-topic --region $AWS_REGION --topic-arn \"$SNS_ARN\"\n\n# 2. Làm rỗng toàn bộ Object Versions + Delete Markers & xóa S3 Backup Bucket\nBUCKET=\"medimind-clinical-backup-$ACCOUNT_ID\"\naws s3api list-object-versions --bucket \"$BUCKET\" --output json | jq '{Objects: ((.Versions // []) + (.DeleteMarkers // []) | map({Key:.Key, VersionId:.VersionId})), Quiet: true}' > /tmp/s3-del.json\n[ \"$(jq '.Objects | length' /tmp/s3-del.json)\" -gt 0 ] && aws s3api delete-objects --bucket \"$BUCKET\" --delete file:///tmp/s3-del.json\naws s3api delete-bucket --bucket \"$BUCKET\" --region $AWS_REGION\n\n# 3. Xóa IAM Instance Profile & IAM Role medimind-ec2-role\naws iam remove-role-from-instance-profile --instance-profile-name medimind-ec2-role --role-name medimind-ec2-role\naws iam delete-instance-profile --instance-profile-name medimind-ec2-role\naws iam delete-role-policy --role-name medimind-ec2-role --policy-name MediMindRuntimeAccess\naws iam detach-role-policy --role-name medimind-ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore\naws iam detach-role-policy --role-name medimind-ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly\naws iam delete-role --role-name medimind-ec2-role\n\n# 4. Xóa S3 VPC Endpoint, Security Groups, Route Tables, IGW, 6 Subnets & VPC lõi\nVPC_ID=$(aws ec2 describe-vpcs --region $AWS_REGION --filters \"Name=cidr,Values=10.0.0.0/16\" --query 'Vpcs[0].VpcId' --output text)\nfor VPCE in $(aws ec2 describe-vpc-endpoints --region $AWS_REGION --filters \"Name=vpc-id,Values=$VPC_ID\" --query 'VpcEndpoints[*].VpcEndpointId' --output text); do\n  aws ec2 delete-vpc-endpoints --region $AWS_REGION --vpc-endpoint-ids \"$VPCE\"\ndone\nfor SG in $(aws ec2 describe-security-groups --region $AWS_REGION --filters \"Name=vpc-id,Values=$VPC_ID\" --query \"SecurityGroups[?GroupName!='default'].GroupId\" --output text); do\n  aws ec2 revoke-security-group-ingress --region $AWS_REGION --group-id \"$SG\" --ip-permissions \"$(aws ec2 describe-security-groups --region $AWS_REGION --group-ids \"$SG\" --query 'SecurityGroups[0].IpPermissions' --output json)\" 2>/dev/null || true\ndone\nfor SG in $(aws ec2 describe-security-groups --region $AWS_REGION --filters \"Name=vpc-id,Values=$VPC_ID\" --query \"SecurityGroups[?GroupName!='default'].GroupId\" --output text); do\n  aws ec2 delete-security-group --region $AWS_REGION --group-id \"$SG\"\ndone\nfor RTB in $(aws ec2 describe-route-tables --region $AWS_REGION --filters \"Name=vpc-id,Values=$VPC_ID\" --query 'RouteTables[?!(Associations[?Main==`true`])].RouteTableId' --output text); do\n  for ASSOC in $(aws ec2 describe-route-tables --region $AWS_REGION --route-table-ids \"$RTB\" --query 'RouteTables[0].Associations[*].RouteTableAssociationId' --output text); do\n    aws ec2 disassociate-route-table --region $AWS_REGION --association-id \"$ASSOC\"\n  done\n  aws ec2 delete-route-table --region $AWS_REGION --route-table-id \"$RTB\"\ndone\nfor IGW in $(aws ec2 describe-internet-gateways --region $AWS_REGION --filters \"Name=attachment.vpc-id,Values=$VPC_ID\" --query 'InternetGateways[*].InternetGatewayId' --output text); do\n  aws ec2 detach-internet-gateway --region $AWS_REGION --internet-gateway-id \"$IGW\" --vpc-id \"$VPC_ID\"\n  aws ec2 delete-internet-gateway --region $AWS_REGION --internet-gateway-id \"$IGW\"\ndone\nfor SUB in $(aws ec2 describe-subnets --region $AWS_REGION --filters \"Name=vpc-id,Values=$VPC_ID\" --query 'Subnets[*].SubnetId' --output text); do\n  aws ec2 delete-subnet --region $AWS_REGION --subnet-id \"$SUB\"\ndone\naws ec2 delete-vpc --region $AWS_REGION --vpc-id \"$VPC_ID\""}, {"num": "Bước 5.6.5", "title": "Bảng Kiểm tra Hậu Dọn dẹp & Đối soát Billing $0.00/ngày (Kế hoạch hậu bảo vệ)", "summary": "Sau khi thực thi các bước `5.6.1` – `5.6.4` hậu bảo vệ và đợi 24 giờ, đối soát đủ 5 hạng mục dưới đây trên AWS Console để xác nhận chi phí phát sinh mới trở về `$0.00/ngày`:", "table": {"headers": ["Dịch vụ kiểm tra", "Trạng thái kỳ vọng sau khi dọn dẹp"], "rows": [["EC2 Instances, EBS Volumes & Snapshots", "`0 running`, `0 unattached volumes`, `0 custom snapshots`"], ["NAT Gateways & Elastic IPs", "`0 available NAT Gateways`, `0 allocated Elastic IPs`"], ["RDS Databases & Amazon EFS", "`0 DB instances`, `0 EFS file systems`"], ["CloudFront & AWS WAF (`us-east-1`)", "`0 distributions`, `0 Web ACLs`"], ["AWS Billing & Cost Explorer (sau 24h)", "Chi phí phát sinh hàng ngày trở về **`$0.00 / ngày`**"]]}}]}
report_index: 5
report_shared: {"code": "5.6"}
title: "Dọn dẹp tài nguyên"
date: "2026-11-28"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# 5.6. Dọn dẹp tài nguyên AWS (Clean up Resources)

> **Trạng thái hiện tại:** ⏳ **Chưa thực hiện xóa** — toàn bộ hạ tầng Multi-AZ vẫn đang duy trì chạy live tại `https://d2typ9pphzk4as.cloudfront.net` để phục vụ demo và nghiệm thu. Hướng dẫn thao tác AWS Console & kịch bản lệnh AWS CLI dưới đây đã được chuẩn bị sẵn theo đúng thứ tự phụ thuộc để chạy ngay sau khi hoàn tất bảo vệ.

## Bước 5.6.1 — Vô hiệu hóa & Xóa Amazon CloudFront và AWS WAF (`us-east-1`)

Bắt đầu dọn dẹp từ lớp biên ngoài cùng để ngắt toàn bộ lưu lượng truy cập vào hạ tầng (`CloudFront` → `AWS WAF Global`).

- **CloudFront Console:** Mở **CloudFront → Distributions** → chọn `E3FNAGSNUILKRW` (`d2typ9pphzk4as.cloudfront.net`) → bấm **Disable**, chờ trạng thái chuyển sang `Deployed (Disabled)` (~5–10 phút) rồi bấm **Delete**.
- **AWS WAF Console:** Mở **AWS WAF & Shield → Web ACLs** → chọn vùng **Global (CloudFront / `us-east-1`)** → chọn `medimind-edge-waf` → bấm **Delete**.

```bash
# CHỈ CHẠY SAU KHI HOÀN TẤT BẢO VỆ & DEMO LIVE
# 1. Disable & xóa CloudFront Distribution E3FNAGSNUILKRW
aws cloudfront get-distribution-config --id E3FNAGSNUILKRW > /tmp/cf-raw.json
ETAG=$(jq -r '.ETag' /tmp/cf-raw.json)
jq '.DistributionConfig.Enabled = false | .DistributionConfig' /tmp/cf-raw.json > /tmp/cf-disabled.json
aws cloudfront update-distribution --id E3FNAGSNUILKRW --if-match "$ETAG" --distribution-config file:///tmp/cf-disabled.json
aws cloudfront wait distribution-deployed --id E3FNAGSNUILKRW
ETAG2=$(aws cloudfront get-distribution-config --id E3FNAGSNUILKRW --query 'ETag' --output text)
aws cloudfront delete-distribution --id E3FNAGSNUILKRW --if-match "$ETAG2"

# 2. Xóa AWS WAF Web ACL medimind-edge-waf (Global / us-east-1)
WAF_INFO=$(aws wafv2 list-web-acls --scope CLOUDFRONT --region us-east-1 --query "WebACLs[?Name=='medimind-edge-waf'] | [0]")
WAF_ID=$(echo "$WAF_INFO" | jq -r '.Id'); WAF_LOCK=$(echo "$WAF_INFO" | jq -r '.LockToken')
aws wafv2 delete-web-acl --name medimind-edge-waf --scope CLOUDFRONT --region us-east-1 --id "$WAF_ID" --lock-token "$WAF_LOCK"
```

> **Lưu ý:** CloudFront bắt buộc phải chuyển `Enabled = false` và chờ triển khai xong (~5–10 phút) trước khi cho phép `delete-distribution`.

## Bước 5.6.2 — Xóa Auto Scaling Group, Golden AMI, ALB & Amazon EFS (`ap-southeast-1`)

Chấm dứt toàn bộ tầng tính toán Multi-AZ (`2 × t3.small`), gỡ Launch Template/Golden AMI/Snapshot, xóa ALB & Target Group và gỡ 2 EFS Mount Targets trước khi xóa file system.

- **EC2 Auto Scaling & Launch Template:** Vào **EC2 → Auto Scaling Groups** xóa `medimind-asg` (tự chấm dứt 2 EC2 & EBS) → xóa Launch Template `medimind-app-lt`.
- **Golden AMI & EBS Snapshot:** Vào **EC2 → AMIs** chọn `medimind-clinical-ami-v1` → **Deregister AMI**, sau đó sang mục **Snapshots** xóa Snapshot đi kèm để tránh phí lưu trữ.
- **ALB & Target Group:** Xóa Load Balancer `medimind-alb` trước, chờ ~30 giây rồi xóa Target Group `medimind-tg`.
- **Amazon EFS:** Mở `medimind-shared-efs` → tab **Network** xóa cả **2 Mount Targets** trước, chờ ~45 giây rồi mới bấm **Delete** file system.

```bash
export AWS_REGION=ap-southeast-1
# 1. Xóa Auto Scaling Group (chấm dứt 2 EC2 & EBS) + Launch Template + Golden AMI & EBS Snapshot
aws autoscaling delete-auto-scaling-group --region $AWS_REGION --auto-scaling-group-name medimind-asg --force-delete
aws ec2 delete-launch-template --region $AWS_REGION --launch-template-name medimind-app-lt
AMI_ID=$(aws ec2 describe-images --owners self --region $AWS_REGION --filters "Name=name,Values=medimind-clinical-ami-v1" --query 'Images[0].ImageId' --output text)
SNAP_IDS=$(aws ec2 describe-images --owners self --region $AWS_REGION --filters "Name=name,Values=medimind-clinical-ami-v1" --query 'Images[0].BlockDeviceMappings[*].Ebs.SnapshotId' --output text)
[ "$AMI_ID" != "None" ] && aws ec2 deregister-image --region $AWS_REGION --image-id "$AMI_ID"
for SNAP in $SNAP_IDS; do [ "$SNAP" != "None" ] && aws ec2 delete-snapshot --region $AWS_REGION --snapshot-id "$SNAP"; done

# 2. Xóa Application Load Balancer & Target Group
ALB_ARN=$(aws elbv2 describe-load-balancers --names medimind-alb --region $AWS_REGION --query 'LoadBalancers[0].LoadBalancerArn' --output text)
TG_ARN=$(aws elbv2 describe-target-groups --names medimind-tg --region $AWS_REGION --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 delete-load-balancer --region $AWS_REGION --load-balancer-arn "$ALB_ARN"
sleep 30
aws elbv2 delete-target-group --region $AWS_REGION --target-group-arn "$TG_ARN"

# 3. Xóa 2 EFS Mount Targets trước rồi xóa Amazon EFS
EFS_ID=$(aws efs describe-file-systems --region $AWS_REGION --query "FileSystems[?Name=='medimind-shared-efs'].FileSystemId | [0]" --output text)
for MT in $(aws efs describe-mount-targets --region $AWS_REGION --file-system-id "$EFS_ID" --query 'MountTargets[*].MountTargetId' --output text); do
  aws efs delete-mount-target --region $AWS_REGION --mount-target-id "$MT"
done
sleep 45
aws efs delete-file-system --region $AWS_REGION --file-system-id "$EFS_ID"
```

## Bước 5.6.3 — Xóa RDS PostgreSQL, 2 NAT Gateways & Giải phóng Elastic IPs

Dọn sạch nhóm tài nguyên tính phí theo giờ lớn nhất trong kiến trúc (`medimind-pg-db`, `2 NAT Gateways` và `2 Elastic IPs`).

- **Amazon RDS:** Vào **RDS → Databases** chọn `medimind-pg-db` → **Actions → Delete**, bỏ tick *Create final snapshot* & *Retain automated backups* → xác nhận `delete me`. Xóa xong vào **Subnet groups** xóa `medimind-db-subnet-group`.
- **NAT Gateways:** Vào **VPC → NAT Gateways** xóa cả **2 NAT Gateways** ở `Public Subnet A` và `Public Subnet B`.
- **Elastic IPs (Rất quan trọng):** Đợi 2 NAT Gateways chuyển sang trạng thái `Deleted`, sau đó vào **VPC → Elastic IPs** chọn 2 IP vừa nhả ra → **Actions → Release Elastic IP addresses**.

```bash
export AWS_REGION=ap-southeast-1
# 1. Xóa RDS PostgreSQL & DB Subnet Group
aws rds delete-db-instance --region $AWS_REGION --db-instance-identifier medimind-pg-db --skip-final-snapshot --delete-automated-backups
aws rds wait db-instance-deleted --region $AWS_REGION --db-instance-identifier medimind-pg-db
aws rds delete-db-subnet-group --region $AWS_REGION --db-subnet-group-name medimind-db-subnet-group

# 2. Xóa 2 NAT Gateways & giải phóng Elastic IPs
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

> **Lưu ý:** Nếu chỉ xóa NAT Gateway mà quên **Release Elastic IP**, AWS vẫn tính phí IPv4 nhàn rỗi (`$0.005/giờ/IP`).

## Bước 5.6.4 — Xóa S3 Backup, ECR, CodeBuild, Secrets Manager, CloudWatch, IAM & VPC

Dọn triệt để các dịch vụ lưu trữ, bí mật, giám sát và tầng mạng lõi `medimind-vpc` (`10.0.0.0/16`) ở bước cuối cùng để không dính lỗi `DependencyViolation`.

- **Amazon S3:** Mở bucket `medimind-clinical-backup-<ACCOUNT_ID>` → bấm **Empty** (bật *Show versions* nếu có Versioning) → bấm **Delete**.
- **ECR, CodeBuild & Secrets Manager:** Xóa kho `medimind-clinical-ai`, project `medimind-docker-build` và 3 secrets (`medimind/app-db`, `medimind/auth-otp`, `medimind/ai-providers`).
- **CloudWatch, SNS & IAM:** Xóa 3 Alarms (`medimind-*`), Log Group `/medimind/clinical-api`, SNS Topic `medimind-ops-alerts` và IAM Role `medimind-ec2-role` *(nên giữ lại AWS Budget `$20` làm chuông cảnh báo an toàn)*.
- **VPC lõi (`medimind-vpc`):** Xóa theo đúng thứ tự: `S3 Gateway Endpoint` → `Security Groups` tùy chỉnh → `Route Tables` tùy chỉnh → **Detach & Delete Internet Gateway** → 6 `Subnets` → **Delete VPC `medimind-vpc`**.

```bash
export AWS_REGION=ap-southeast-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# 1. Xóa ECR, CodeBuild, 3 Secrets Manager, CloudWatch Logs/Alarms & SNS Topic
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

# 2. Làm rỗng toàn bộ Object Versions + Delete Markers & xóa S3 Backup Bucket
BUCKET="medimind-clinical-backup-$ACCOUNT_ID"
aws s3api list-object-versions --bucket "$BUCKET" --output json | jq '{Objects: ((.Versions // []) + (.DeleteMarkers // []) | map({Key:.Key, VersionId:.VersionId})), Quiet: true}' > /tmp/s3-del.json
[ "$(jq '.Objects | length' /tmp/s3-del.json)" -gt 0 ] && aws s3api delete-objects --bucket "$BUCKET" --delete file:///tmp/s3-del.json
aws s3api delete-bucket --bucket "$BUCKET" --region $AWS_REGION

# 3. Xóa IAM Instance Profile & IAM Role medimind-ec2-role
aws iam remove-role-from-instance-profile --instance-profile-name medimind-ec2-role --role-name medimind-ec2-role
aws iam delete-instance-profile --instance-profile-name medimind-ec2-role
aws iam delete-role-policy --role-name medimind-ec2-role --policy-name MediMindRuntimeAccess
aws iam detach-role-policy --role-name medimind-ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam detach-role-policy --role-name medimind-ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
aws iam delete-role --role-name medimind-ec2-role

# 4. Xóa S3 VPC Endpoint, Security Groups, Route Tables, IGW, 6 Subnets & VPC lõi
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

## Bước 5.6.5 — Bảng Kiểm tra Hậu Dọn dẹp & Đối soát Billing `$0.00/ngày`

Sau khi thực thi các bước `5.6.1` – `5.6.4` hậu bảo vệ và đợi 24 giờ, đối soát đủ 5 hạng mục dưới đây trên AWS Console để xác nhận chi phí phát sinh mới trở về `$0.00/ngày`:

| Dịch vụ kiểm tra | Trạng thái kỳ vọng sau khi dọn dẹp |
| --- | --- |
| EC2 Instances, EBS Volumes & Snapshots | `0 running`, `0 unattached volumes`, `0 custom snapshots` |
| NAT Gateways & Elastic IPs | `0 available NAT Gateways`, `0 allocated Elastic IPs` |
| RDS Databases & Amazon EFS | `0 DB instances`, `0 EFS file systems` |
| CloudFront & AWS WAF (`us-east-1`) | `0 distributions`, `0 Web ACLs` |
| AWS Billing & Cost Explorer (sau 24h) | Chi phí phát sinh hàng ngày trở về **`$0.00 / ngày`** |
