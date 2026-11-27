# UzCloud Documentation

User guide for the UzCloud cloud management console — **[console.uzcloud.uz](https://console.uzcloud.uz)**.

Other languages: [Русский](../ru/README.md) · [Oʻzbekcha](../uz/README.md)

## Contents

### Getting Started

- [Introduction](getting-started/introduction.md)
- [Profile Setup](getting-started/profile-setup.md)

### Security

- [Security Checklist](security/security-checklist.md)
- [Update the Operating System](security/update-os.md)
- [SSH Hardening](security/ssh-hardening.md)
- [Network Access](security/network-access.md)
- [Account Security](security/account-security.md)
- [CVE-2026-98432: Linux Kernel TCP Vulnerability](security/vulnerabilities/cve-2026-98432.md)

### Projects

- [Create Project](projects/create-project.md)

### Compute

- [Compute Instance](compute/compute-instance.md)
- [Instance Overview](compute/instance-overview.md)
- [Monitoring Resources](compute/monitoring-resources.md)
- **VM Settings**
  - [Block Storage](compute/vm-settings/block-storage.md)
  - [Change Plan](compute/vm-settings/change-plan.md)
  - [Change Hostname](compute/vm-settings/change-hostname.md)
  - [Change OS](compute/vm-settings/change-os.md)
  - [Reset Password](compute/vm-settings/reset-password.md)
  - [Change Startup Script](compute/vm-settings/change-startup-script.md)
  - [Firewall](compute/vm-settings/firewall.md)
  - [Port Forwarding](compute/vm-settings/port-forwarding.md)
  - [Networks](compute/vm-settings/networks.md)
  - [SSH Keys](compute/vm-settings/ssh-keys.md)
  - [Settings](compute/vm-settings/settings.md)
- [Console Access](compute/console-access.md)
- [Instance Backups](compute/instance-backups.md)
- [VM Activity Logs](compute/vm-activity-logs.md)
- [Connect With SSH](compute/connect-with-ssh.md)
- [Connect With RDP](compute/connect-with-rdp.md)

### Volumes

- [Create Volume](volumes/create-volume.md)

### Volume Snapshots

- [Create Volume Snapshot](volume-snapshots/create-volume-snapshot.md)

### VM Snapshots

- [Server Snapshots](vm-snapshots/create-instance-snapshot.md)

### Backups

- [Create Backups](backups/create-backups.md)

### Schedules

- [Schedules](schedules/schedules.md)

### Templates

- [Create Templates](templates/create-templates.md)

### ISOs

- [Import ISO](iso/import-iso.md)

### Affinity Groups

- [Affinity Groups](affinity-groups/create-affinity-groups.md)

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

### Networks

- **VPC Network**
  - [Create VPC Networks](networks/vpc-network/create-vpc-network.md)
  - [Network Overview](networks/vpc-network/network-overview.md)
  - [Add Network](networks/vpc-network/add-network.md)
  - [Public IP Address](networks/vpc-network/public-ip-address.md)
  - [Network ACL List](networks/vpc-network/network-acl-list.md)
  - [VPN Gateway](networks/vpc-network/vpn-gateway.md)
  - [VPN Connections](networks/vpc-network/vpn-connections.md)
  - [Associated VMs](networks/vpc-network/associated-vms.md)
- **Public Network**
  - [Create Public Network](networks/public-network/create-public-network.md)
  - [Network Overview](networks/public-network/network-overview.md)
  - [Egress Rules](networks/public-network/egress-rules.md)
  - [Public IP Addresses](networks/public-network/public-ip-addresses.md)
  - [Associated VMs](networks/public-network/associated-vms.md)
- [Public IP Address](networks/public-ip-address.md)
- [VPN Users](networks/vpn-users.md)
- [VPN Customer Gateway](networks/vpn-customer-gateway.md)

### Load Balancer

- [Load Balancer](load-balancer/load-balancer.md)

### Billing

- [Billing Summary](billing/billing-summary.md)
- [Subscriptions](billing/subscriptions.md)
- [Transactions](billing/transactions.md)
- [Account Statement](billing/account-statement.md)

### Support

- [Support](support/support.md)
