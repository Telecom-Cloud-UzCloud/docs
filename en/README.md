# UzCloud Documentation

User guide for the UzCloud cloud management console — **[console.uzcloud.uz](https://console.uzcloud.uz)**.

Other languages: [Русский](../ru/README.md) · [Oʻzbekcha](../uz/README.md)

## Contents

### Getting Started

- [Introduction](getting-started/introduction.md)
- [Account Settings](getting-started/profile-setup.md)
- [Projects](projects/create-project.md)

### Security

- [Security Checklist](security/security-checklist.md)
- [Update the Operating System](security/update-os.md)
- [SSH Hardening](security/ssh-hardening.md)
- [Network Access](security/network-access.md)
- [Account Security](security/account-security.md)
- [CVE-2026-98432: Linux Kernel TCP Vulnerability](security/vulnerabilities/cve-2026-98432.md)

### Virtual Machines

- [Create a Virtual Machine](compute/compute-instance.md)
- [Virtual Machine Page](compute/instance-overview.md)
- [Monitoring Resources](compute/monitoring-resources.md)
- **Server Management**
  - [Overview](compute/vm-settings/settings.md)
  - [Change Plan](compute/vm-settings/change-plan.md)
  - [Change Operating System](compute/vm-settings/change-os.md)
  - [Change Hostname](compute/vm-settings/change-hostname.md)
  - [Reset Password](compute/vm-settings/reset-password.md)
  - [Startup Script](compute/vm-settings/change-startup-script.md)
  - [Server SSH Keys](compute/vm-settings/ssh-keys.md)
  - [Firewall](compute/vm-settings/firewall.md)
  - [Server Disks](compute/vm-settings/block-storage.md)
  - [Server Network](compute/vm-settings/networks.md)
- [Console Access](compute/console-access.md)
- [Connect With SSH](compute/connect-with-ssh.md)
- [Connect With RDP](compute/connect-with-rdp.md)
- [Server Backups](compute/instance-backups.md)
- [VM Activity Log](compute/vm-activity-logs.md)
- [Affinity Groups](affinity-groups/create-affinity-groups.md)

### Images

- [Images and Templates](templates/create-templates.md)
- [ISO Images](iso/import-iso.md)

### Disks

- [Disks](volumes/create-volume.md)
- [Disk Snapshots](volume-snapshots/create-volume-snapshot.md)

### Backups

- [Backups](backups/create-backups.md)
- [Server Snapshots](vm-snapshots/create-instance-snapshot.md)

### SSH Keys

- [SSH Keys](ssh-keys/ssh-keys.md)

### Kubernetes

- [Create Kubernetes Cluster](kubernetes/create-kubernetes-cluster.md)
- [Kubernetes Cluster Overview](kubernetes/kubernetes-cluster-overview.md)
- [Kubernetes Cluster via CLI](kubernetes/kubernetes-cluster-via-cli.md)
- [Kubernetes Dashboard UI Access](kubernetes/kubernetes-dashboard-ui-access.md)

### Object Storage (Ceph)

- [Create Object Storage](object-storage/create-object-storage.md)
- [Manage Object Storage](object-storage/manage-object-storage.md)
- [Connecting over S3](object-storage/connection.md)
- **Working with Buckets**
  - [Object Versioning](object-storage/buckets/versioning.md)
  - [Object Lock](object-storage/buckets/object-lock.md)
  - [Object Lifecycle](object-storage/buckets/lifecycle.md)
  - [CORS Setup](object-storage/buckets/cors.md)
  - [Bucket Policy](object-storage/buckets/bucket-policy.md)
  - [Static Website](object-storage/buckets/static-website.md)
- **Working with Objects**
  - [Object Headers](object-storage/objects/object-headers.md)
  - [Multipart Upload](object-storage/objects/multipart-upload.md)
  - [Presigned URL](object-storage/objects/presigned-url.md)
- **Tools**
  - [AWS CLI](object-storage/tools/aws-cli.md)
  - [s3cmd](object-storage/tools/s3cmd.md)
  - [rclone](object-storage/tools/rclone.md)
  - [s3fs](object-storage/tools/s3fs.md)
  - [Cyberduck](object-storage/tools/cyberduck.md)
  - [S3 Browser](object-storage/tools/s3-browser.md)
- **Working from Code**
  - [Python (boto3)](object-storage/sdk/python.md)
  - [JavaScript (Node.js)](object-storage/sdk/javascript.md)
  - [PHP](object-storage/sdk/php.md)
  - [Go](object-storage/sdk/go.md)
  - [Java](object-storage/sdk/java.md)
  - [C# / .NET](object-storage/sdk/dotnet.md)
  - [Laravel](object-storage/sdk/laravel.md)
  - [Django](object-storage/sdk/django.md)
- **Practical Examples**
  - [Server Backups with restic](object-storage/examples/server-backup-restic.md)
  - [Database Backups](object-storage/examples/database-backup.md)
  - [Nginx Proxy for S3](object-storage/examples/nginx-proxy.md)

### Monitoring

- [Monitoring](monitoring/monitoring.md)

### Marketplace

- [Marketplace](marketplace/marketplace.md)

### Networks

- [Isolated Networks](networks/isolated-network.md)
- **VPC**
  - [VPC](networks/vpc-network/create-vpc-network.md)
  - [VPC Subnets](networks/vpc-network/add-network.md)
  - [ACL Lists](networks/vpc-network/network-acl-list.md)
  - [Routes and Private Gateways](networks/vpc-network/routes.md)
  - [VPC VPN Gateway](networks/vpc-network/vpn-gateway.md)
- [Public IP Addresses](networks/public-ip-address.md)
- [Firewall](networks/firewall.md)
- [VPN Users](networks/vpn-users.md)
- [Customer VPN Gateways](networks/vpn-customer-gateway.md)

### Load Balancers

- [Load Balancer](load-balancer/load-balancer.md)

### Billing

- [Billing and Balance](billing/billing-summary.md)
- [Invoices](billing/account-statement.md)
- [Charges](billing/charges.md)
- [Subscriptions](billing/subscriptions.md)
- [Payments](billing/transactions.md)
- [Budget](billing/budget.md)

### Developer Tools

- [API](developer/api.md)
- [CLI](developer/cli.md)
- [Terraform](developer/terraform.md)

### Support

- [Support](support/support.md)
