# Документация UzCloud

Руководство пользователя консоли управления облаком UzCloud — **[console.uzcloud.uz](https://console.uzcloud.uz)**.

Другие языки: [English](../en/README.md) · [Oʻzbekcha](../uz/README.md)

## Содержание

### Начало работы

- [Введение](getting-started/introduction.md)
- [Настройка профиля](getting-started/profile-setup.md)

### Безопасность

- [Чек-лист безопасности](security/security-checklist.md)
- [Обновление операционной системы](security/update-os.md)
- [Защита SSH](security/ssh-hardening.md)
- [Сетевой доступ](security/network-access.md)
- [Безопасность аккаунта](security/account-security.md)
- [CVE-2026-98432: уязвимость TCP в ядре Linux](security/vulnerabilities/cve-2026-98432.md)

### Проекты

- [Создание проекта](projects/create-project.md)

### Вычисления

- [Виртуальная машина](compute/compute-instance.md)
- [Обзор виртуальной машины](compute/instance-overview.md)
- [Мониторинг ресурсов](compute/monitoring-resources.md)
- **Настройки ВМ**
  - [Блочное хранилище](compute/vm-settings/block-storage.md)
  - [Смена тарифного плана](compute/vm-settings/change-plan.md)
  - [Изменение имени хоста](compute/vm-settings/change-hostname.md)
  - [Смена ОС](compute/vm-settings/change-os.md)
  - [Сброс пароля](compute/vm-settings/reset-password.md)
  - [Изменение скрипта запуска](compute/vm-settings/change-startup-script.md)
  - [Межсетевой экран](compute/vm-settings/firewall.md)
  - [Проброс портов](compute/vm-settings/port-forwarding.md)
  - [Сети](compute/vm-settings/networks.md)
  - [SSH-ключи](compute/vm-settings/ssh-keys.md)
  - [Параметры ВМ](compute/vm-settings/settings.md)
- [Доступ к консоли](compute/console-access.md)
- [Резервные копии ВМ](compute/instance-backups.md)
- [Журнал активности ВМ](compute/vm-activity-logs.md)
- [Подключение по SSH](compute/connect-with-ssh.md)
- [Подключение по RDP](compute/connect-with-rdp.md)

### Тома

- [Создание тома](volumes/create-volume.md)

### Снимки томов

- [Создание снимка тома](volume-snapshots/create-volume-snapshot.md)

### Снимки ВМ

- [Снапшоты сервера](vm-snapshots/create-instance-snapshot.md)

### Резервные копии

- [Создание резервных копий](backups/create-backups.md)

### Расписания

- [Расписания](schedules/schedules.md)

### Шаблоны

- [Создание шаблонов](templates/create-templates.md)

### ISO-образы

- [Импорт ISO](iso/import-iso.md)

### Группы привязки

- [Группы соседства](affinity-groups/create-affinity-groups.md)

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

### Сети

- **VPC-сеть**
  - [Создание VPC-сетей](networks/vpc-network/create-vpc-network.md)
  - [Обзор сети](networks/vpc-network/network-overview.md)
  - [Добавление сети](networks/vpc-network/add-network.md)
  - [Публичный IP-адрес](networks/vpc-network/public-ip-address.md)
  - [Список сетевых ACL](networks/vpc-network/network-acl-list.md)
  - [VPN-шлюз](networks/vpc-network/vpn-gateway.md)
  - [VPN-соединения](networks/vpc-network/vpn-connections.md)
  - [Связанные ВМ](networks/vpc-network/associated-vms.md)
- **Публичная сеть**
  - [Создание публичной сети](networks/public-network/create-public-network.md)
  - [Обзор сети](networks/public-network/network-overview.md)
  - [Правила исходящего трафика](networks/public-network/egress-rules.md)
  - [Публичные IP-адреса](networks/public-network/public-ip-addresses.md)
  - [Связанные ВМ](networks/public-network/associated-vms.md)
- [Публичный IP-адрес](networks/public-ip-address.md)
- [Пользователи VPN](networks/vpn-users.md)
- [Клиентский VPN-шлюз](networks/vpn-customer-gateway.md)

### Балансировщик нагрузки

- [Балансировщик нагрузки](load-balancer/load-balancer.md)

### Биллинг

- [Сводка по биллингу](billing/billing-summary.md)
- [Подписки](billing/subscriptions.md)
- [Транзакции](billing/transactions.md)
- [Выписка по аккаунту](billing/account-statement.md)

### Поддержка

- [Поддержка](support/support.md)
