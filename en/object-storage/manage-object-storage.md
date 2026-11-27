# Manage Object Storage

Click a storage in **Объектное хранилище** (Object storage) to open its page. It has three tabs: **Обзор** (Overview), **Бакеты** (Buckets) and **Ключи доступа** (Access keys). You can delete the storage with the trash icon in the page header.

## Overview

The **Обзор** (Overview) tab shows the used size, number of files and buckets and the cost, as well as the S3 connection settings: **Endpoint** and **Регион S3** (S3 region) with ready-made AWS CLI commands.

![Storage overview](../../images/os-overview.png)

At the bottom of the tab is **Увеличить объем** (Increase size): enter a new size and click **Увеличить** (Increase). The quota can only be increased, not decreased.

## Access Keys

A key (access key and secret key) gives programs access to the storage via S3. The first key is created together with the storage.

![Access keys](../../images/os-keys.png)

- The copy icon next to the access key copies it.
- **Показать секрет** (Show secret, the eye icon) shows the secret key, and the download icon downloads the key as a file.
- **Создать ключ** (Create key) creates a second key. There can be at most two active keys: the second one lets you rotate the key without downtime.
- The trash icon revokes the key — programs using it lose access.

> [!IMPORTANT]
> Keep the secret key in a password manager and don't publish it in code. If a key may have leaked, create a new one, switch programs to it and revoke the old one.

## Buckets

A **bucket** is a container for objects with its own address and access rights.

### Create a Bucket

1. On the **Бакеты** (Buckets) tab, click **Создать бакет** (Create bucket).
2. Enter the **Имя бакета** (Bucket name): lowercase Latin letters, digits, dots and hyphens, 3 to 55 characters.
3. Enable if needed:
   - **Версионирование** (Versioning) — keeps all object versions, so an overwritten or deleted file can be restored — see **[Object Versioning](buckets/versioning.md)**;
   - **Блокировка объектов (Object Lock)** — prevents changing and deleting objects; it can be enabled only at creation and permanently — see **[Object Lock](buckets/object-lock.md)**.
4. Click **Создать бакет** (Create bucket).

![Create a bucket](../../images/os-bucket-create.png)

> [!IMPORTANT]
> The cloud appends the account number to the bucket name: `demo-files` becomes, for example, `demo-files-000123`. In S3 clients and SDKs, use the full name exactly as shown in the bucket list.

A new bucket is private. The bucket **…** menu has **Сделать публичным** (Make public), **Копировать URL** (Copy URL) and **Удалить** (Delete).

![Buckets](../../images/os-buckets.png)

### Public Access

**Сделать публичным** (Make public) opens the bucket for reading: anyone on the internet can read and download all objects in the bucket by link, without access keys.

![Public access](../../images/os-bucket-public.png)

Open access only for buckets with public files, such as website static files. Finer-grained permissions are set with a **[Bucket Policy](buckets/bucket-policy.md)**.

### Files in a Bucket

Click a bucket to open the file manager. Here you can create folders (**Новая папка** — New folder), upload files (**Загрузить** — Upload, or drag and drop, up to 100 MB per file) and search objects by name.

![Files in a bucket](../../images/os-bucket-files.png)

The file **…** menu has **Скачать** (Download), **Копировать временную ссылку** (Copy temporary link, a presigned URL), **Сделать публичным** (Make public) and **Удалить** (Delete).

> [!WARNING]
> When you upload through the console, a timestamp is added to the file name: `index.html` is saved as `index.html-20261127055025.html`. If file names matter — for example, for a **[static website](buckets/static-website.md)** or links from an application — upload files with an S3 client: **[AWS CLI](tools/aws-cli.md)**, **[rclone](tools/rclone.md)** or **[Cyberduck](tools/cyberduck.md)**.

> [!TIP]
> **See also:**
>
> - **[Connect via S3](connection.md)**
> - **[Create Object Storage](create-object-storage.md)**
