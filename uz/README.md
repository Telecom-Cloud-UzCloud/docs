# UzCloud hujjatlari

UzCloud bulutni boshqarish konsoli boʻyicha foydalanuvchi qoʻllanmasi — **[console.uzcloud.uz](https://console.uzcloud.uz)**.

Boshqa tillar: [English](../en/README.md) · [Русский](../ru/README.md)

## Mundarija

### Ishni boshlash

- [Kirish](getting-started/introduction.md)
- [Hisob sozlamalari](getting-started/profile-setup.md)
- [Loyihalar](projects/create-project.md)

### Xavfsizlik

- [Xavfsizlik boʻyicha nazorat roʻyxati](security/security-checklist.md)
- [Operatsion tizimni yangilash](security/update-os.md)
- [SSH himoyasi](security/ssh-hardening.md)
- [Tarmoqqa kirish](security/network-access.md)
- [Hisob xavfsizligi](security/account-security.md)
- [CVE-2026-98432: Linux yadrosidagi TCP zaifligi](security/vulnerabilities/cve-2026-98432.md)

### Virtual mashinalar

- [Virtual mashina yaratish](compute/compute-instance.md)
- [Virtual mashina sahifasi](compute/instance-overview.md)
- [Resurslar monitoringi](compute/monitoring-resources.md)
- **Serverni boshqarish**
  - [Sharh](compute/vm-settings/settings.md)
  - [Tarifni oʻzgartirish](compute/vm-settings/change-plan.md)
  - [Operatsion tizimni oʻzgartirish](compute/vm-settings/change-os.md)
  - [Xost nomini oʻzgartirish](compute/vm-settings/change-hostname.md)
  - [Parolni tiklash](compute/vm-settings/reset-password.md)
  - [Ishga tushirish skripti](compute/vm-settings/change-startup-script.md)
  - [Server SSH kalitlari](compute/vm-settings/ssh-keys.md)
  - [Xavfsizlik devori](compute/vm-settings/firewall.md)
  - [Server disklari](compute/vm-settings/block-storage.md)
  - [Server tarmogʻi](compute/vm-settings/networks.md)
- [Konsolga kirish](compute/console-access.md)
- [SSH orqali ulanish](compute/connect-with-ssh.md)
- [RDP orqali ulanish](compute/connect-with-rdp.md)
- [Server zaxira nusxalari](compute/instance-backups.md)
- [VM faollik jurnali](compute/vm-activity-logs.md)
- [Qoʻshnichilik guruhlari](affinity-groups/create-affinity-groups.md)

### Obrazlar

- [Obrazlar va shablonlar](templates/create-templates.md)
- [ISO obrazlar](iso/import-iso.md)

### Disklar

- [Disklar](volumes/create-volume.md)
- [Disk snapshotlari](volume-snapshots/create-volume-snapshot.md)

### Zaxira nusxalar

- [Zaxira nusxalar](backups/create-backups.md)
- [Server snapshotlari](vm-snapshots/create-instance-snapshot.md)

### SSH kalitlar

- [SSH kalitlar](ssh-keys/ssh-keys.md)

### Kubernetes

- [Kubernetes klasterini yaratish](kubernetes/create-kubernetes-cluster.md)
- [Kubernetes klasteri sharhi](kubernetes/kubernetes-cluster-overview.md)
- [CLI orqali Kubernetes klasteri](kubernetes/kubernetes-cluster-via-cli.md)
- [Kubernetes Dashboard’ga kirish](kubernetes/kubernetes-dashboard-ui-access.md)

### Obyektli xotira (Ceph)

- [Obyektli xotira yaratish](object-storage/create-object-storage.md)
- [Obyektli xotirani boshqarish](object-storage/manage-object-storage.md)
- [S3 orqali ulanish](object-storage/connection.md)
- **Bucketlar bilan ishlash**
  - [Obyektlarni versiyalash](object-storage/buckets/versioning.md)
  - [Object Lock](object-storage/buckets/object-lock.md)
  - [Obyektlarning hayot sikli](object-storage/buckets/lifecycle.md)
  - [CORS’ni sozlash](object-storage/buckets/cors.md)
  - [Bucket Policy](object-storage/buckets/bucket-policy.md)
  - [Statik sayt](object-storage/buckets/static-website.md)
- **Obyektlar bilan ishlash**
  - [Obyekt sarlavhalari](object-storage/objects/object-headers.md)
  - [Multipart yuklash](object-storage/objects/multipart-upload.md)
  - [Presigned URL](object-storage/objects/presigned-url.md)
- **Vositalar**
  - [AWS CLI](object-storage/tools/aws-cli.md)
  - [s3cmd](object-storage/tools/s3cmd.md)
  - [rclone](object-storage/tools/rclone.md)
  - [s3fs](object-storage/tools/s3fs.md)
  - [Cyberduck](object-storage/tools/cyberduck.md)
  - [S3 Browser](object-storage/tools/s3-browser.md)
- **Koddan ishlash**
  - [Python (boto3)](object-storage/sdk/python.md)
  - [JavaScript (Node.js)](object-storage/sdk/javascript.md)
  - [PHP](object-storage/sdk/php.md)
  - [Go](object-storage/sdk/go.md)
  - [Java](object-storage/sdk/java.md)
  - [C# / .NET](object-storage/sdk/dotnet.md)
  - [Laravel](object-storage/sdk/laravel.md)
  - [Django](object-storage/sdk/django.md)
- **Amaliy misollar**
  - [restic bilan server zaxira nusxalari](object-storage/examples/server-backup-restic.md)
  - [Maʼlumotlar bazalari zaxira nusxalari](object-storage/examples/database-backup.md)
  - [S3’ni Nginx orqali proksilash](object-storage/examples/nginx-proxy.md)

### Monitoring

- [Monitoring](monitoring/monitoring.md)

### Marketpleys

- [Marketpleys](marketplace/marketplace.md)

### Tarmoqlar

- [Izolyatsiyalangan tarmoqlar](networks/isolated-network.md)
- **VPC**
  - [VPC](networks/vpc-network/create-vpc-network.md)
  - [VPC quyi tarmoqlari](networks/vpc-network/add-network.md)
  - [ACL roʻyxatlari](networks/vpc-network/network-acl-list.md)
  - [Marshrutlar va xususiy shlyuzlar](networks/vpc-network/routes.md)
  - [VPC VPN shlyuzi](networks/vpc-network/vpn-gateway.md)
- [Ommaviy IP manzillar](networks/public-ip-address.md)
- [Xavfsizlik devori](networks/firewall.md)
- [VPN foydalanuvchilar](networks/vpn-users.md)
- [Mijoz VPN shlyuzlari](networks/vpn-customer-gateway.md)

### Muvozanatlagichlar

- [Yuklama muvozanatlagich](load-balancer/load-balancer.md)

### Billing

- [Billing va balans](billing/billing-summary.md)
- [Hisob-fakturalar](billing/account-statement.md)
- [Hisoblashlar](billing/charges.md)
- [Obunalar](billing/subscriptions.md)
- [Toʻlovlar](billing/transactions.md)
- [Byudjet](billing/budget.md)

### Dasturchilar uchun vositalar

- [API](developer/api.md)
- [CLI](developer/cli.md)
- [Terraform](developer/terraform.md)

### Qoʻllab-quvvatlash

- [Qoʻllab-quvvatlash](support/support.md)
