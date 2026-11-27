# Документация UzCloud

Руководство пользователя консоли управления облаком UzCloud — **[console.uzcloud.uz](https://console.uzcloud.uz)**.

Другие языки: [English](../en/README.md) · [Oʻzbekcha](../uz/README.md)

## Содержание

### Начало работы

- [Введение](getting-started/introduction.md)
- [Настройки аккаунта](getting-started/profile-setup.md)
- [Проекты](projects/create-project.md)

### Безопасность

- [Чек-лист безопасности](security/security-checklist.md)
- [Обновление операционной системы](security/update-os.md)
- [Защита SSH](security/ssh-hardening.md)
- [Сетевой доступ](security/network-access.md)
- [Безопасность аккаунта](security/account-security.md)
- [CVE-2026-98432: уязвимость TCP в ядре Linux](security/vulnerabilities/cve-2026-98432.md)

### Виртуальные машины

- [Создание виртуальной машины](compute/compute-instance.md)
- [Страница виртуальной машины](compute/instance-overview.md)
- [Мониторинг ресурсов](compute/monitoring-resources.md)
- **Управление сервером**
  - [Обзор](compute/vm-settings/settings.md)
  - [Смена тарифа](compute/vm-settings/change-plan.md)
  - [Смена операционной системы](compute/vm-settings/change-os.md)
  - [Смена имени хоста](compute/vm-settings/change-hostname.md)
  - [Сброс пароля](compute/vm-settings/reset-password.md)
  - [Скрипт запуска](compute/vm-settings/change-startup-script.md)
  - [SSH-ключи сервера](compute/vm-settings/ssh-keys.md)
  - [Файрвол](compute/vm-settings/firewall.md)
  - [Диски сервера](compute/vm-settings/block-storage.md)
  - [Сеть сервера](compute/vm-settings/networks.md)
- [Доступ к консоли](compute/console-access.md)
- [Подключение по SSH](compute/connect-with-ssh.md)
- [Подключение по RDP](compute/connect-with-rdp.md)
- [Бэкапы сервера](compute/instance-backups.md)
- [Журнал активности ВМ](compute/vm-activity-logs.md)
- [Группы соседства](affinity-groups/create-affinity-groups.md)

### Образы

- [Образы и шаблоны](templates/create-templates.md)
- [ISO-образы](iso/import-iso.md)

### Диски

- [Диски](volumes/create-volume.md)
- [Снапшоты дисков](volume-snapshots/create-volume-snapshot.md)

### Резервные копии

- [Резервные копии](backups/create-backups.md)
- [Снапшоты сервера](vm-snapshots/create-instance-snapshot.md)

### SSH-ключи

- [SSH-ключи](ssh-keys/ssh-keys.md)

### Kubernetes

- [Создание кластера Kubernetes](kubernetes/create-kubernetes-cluster.md)
- [Обзор кластера Kubernetes](kubernetes/kubernetes-cluster-overview.md)
- [Кластер Kubernetes через CLI](kubernetes/kubernetes-cluster-via-cli.md)
- [Доступ к Kubernetes Dashboard](kubernetes/kubernetes-dashboard-ui-access.md)

### Объектное хранилище (Ceph)

- [Создание объектного хранилища](object-storage/create-object-storage.md)
- [Управление объектным хранилищем](object-storage/manage-object-storage.md)
- [Подключение по S3](object-storage/connection.md)
- **Работа с бакетами**
  - [Версионирование объектов](object-storage/buckets/versioning.md)
  - [Object Lock](object-storage/buckets/object-lock.md)
  - [Жизненный цикл объектов](object-storage/buckets/lifecycle.md)
  - [Настройка CORS](object-storage/buckets/cors.md)
  - [Bucket Policy](object-storage/buckets/bucket-policy.md)
  - [Статический сайт](object-storage/buckets/static-website.md)
- **Работа с объектами**
  - [Заголовки объектов](object-storage/objects/object-headers.md)
  - [Мультипарт-загрузка](object-storage/objects/multipart-upload.md)
  - [Presigned URL](object-storage/objects/presigned-url.md)
- **Инструменты**
  - [AWS CLI](object-storage/tools/aws-cli.md)
  - [s3cmd](object-storage/tools/s3cmd.md)
  - [rclone](object-storage/tools/rclone.md)
  - [s3fs](object-storage/tools/s3fs.md)
  - [Cyberduck](object-storage/tools/cyberduck.md)
  - [S3 Browser](object-storage/tools/s3-browser.md)
- **Работа из кода**
  - [Python (boto3)](object-storage/sdk/python.md)
  - [JavaScript (Node.js)](object-storage/sdk/javascript.md)
  - [PHP](object-storage/sdk/php.md)
  - [Go](object-storage/sdk/go.md)
  - [Java](object-storage/sdk/java.md)
  - [C# / .NET](object-storage/sdk/dotnet.md)
  - [Laravel](object-storage/sdk/laravel.md)
  - [Django](object-storage/sdk/django.md)
- **Практические примеры**
  - [Бэкапы сервера с restic](object-storage/examples/server-backup-restic.md)
  - [Бэкапы баз данных](object-storage/examples/database-backup.md)
  - [Проксирование S3 через Nginx](object-storage/examples/nginx-proxy.md)

### Мониторинг

- [Мониторинг](monitoring/monitoring.md)

### Маркетплейс

- [Маркетплейс](marketplace/marketplace.md)

### Сети

- [Изолированные сети](networks/isolated-network.md)
- **VPC**
  - [VPC](networks/vpc-network/create-vpc-network.md)
  - [Подсети VPC](networks/vpc-network/add-network.md)
  - [Списки ACL](networks/vpc-network/network-acl-list.md)
  - [Маршруты и частные шлюзы](networks/vpc-network/routes.md)
  - [VPN-шлюз VPC](networks/vpc-network/vpn-gateway.md)
- [Публичные IP-адреса](networks/public-ip-address.md)
- [Файрвол](networks/firewall.md)
- [VPN-пользователи](networks/vpn-users.md)
- [Клиентские VPN-шлюзы](networks/vpn-customer-gateway.md)

### Балансировщики

- [Балансировщик нагрузки](load-balancer/load-balancer.md)

### Биллинг

- [Биллинг и баланс](billing/billing-summary.md)
- [Счета](billing/account-statement.md)
- [Начисления](billing/charges.md)
- [Подписки](billing/subscriptions.md)
- [Платежи](billing/transactions.md)
- [Бюджет](billing/budget.md)

### Инструменты разработчика

- [API](developer/api.md)
- [CLI](developer/cli.md)
- [Terraform](developer/terraform.md)

### Поддержка

- [Поддержка](support/support.md)
