# Create Object Storage

UzCloud **object storage** is S3-compatible storage based on **Ceph**. It suits backups, media files, website static files and logs, and works with any S3 clients and SDKs.

A storage is a quota for the amount of data. Buckets are created inside it: they are free, only the storage size is billed.

![Object storage](../../images/os-list.png)

## Create a Storage

1. Open **Объектное хранилище** (Object storage) and click **Создать хранилище** (Create storage).
2. Select the **Регион** (Region) — it defines the S3 endpoint clients connect to.
3. Select the **Тип хранилища** (Storage type).
4. Set the **Объем** (Size) in GB — from 20 GB. You can increase it later.

![Region, type and size](../../images/os-create-1.png)

5. Enter the **Название** (Name) — only you see it.
6. Select the **Период оплаты** (Billing period): **Почасовая** (Hourly), **Помесячная** (Monthly) or **Поквартальная** (Quarterly).
7. Check **Ваш заказ** (Your order) and click **Создать хранилище** (Create storage).

![Name and billing](../../images/os-create-2.png)

> [!NOTE]
> The price for a custom size is calculated from the rate card after creation and shown on the storage page.

After creation, the storage page opens. Next, create a bucket and get an access key — see **[Manage Object Storage](manage-object-storage.md)**.

> [!TIP]
> **See also:**
>
> - **[Connect via S3](connection.md)**
