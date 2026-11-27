# Connecting over S3

UzCloud Object Storage is compatible with the Amazon S3 API: you can work with it from the console and from any S3 client or SDK. This article lists the parameters that every client needs.

## Connection Parameters

| Parameter | Value |
|---|---|
| Endpoint | `https://s3.uzcstorage.uz` |
| Region | `default` |
| Addressing style | path-style: `https://s3.uzcstorage.uz/<bucket>/<object>` |
| Access Key / Secret Key | the keys of your object store |

> [!IMPORTANT]
> Use the full bucket name exactly as it is shown in the console: the cloud appends the account number to it, for example `demo-files-000123`.

## Access Keys

1. Open **Объектное хранилище** (Object storage) and click your storage.
2. Go to the **Ключи доступа** (Access keys) tab. The access key is shown in the list; the secret key is revealed with **Показать секрет** (Show secret, the eye icon), and the download icon downloads the key as a file.
3. Store the secret key in a password manager. If it may have leaked, create a new key (**Создать ключ** — Create key) and revoke the old one.

![Access keys](../../images/os-keys.png)

See **[Manage Object Storage](manage-object-storage.md#access-keys)**.

## Client Settings

In addition to the endpoint, region and keys, check two settings in your tool or SDK:

- **Path-style addressing** must be enabled. The option is called differently in different clients: `addressing_style = path`, `forcePathStyle`, `use_path_style_endpoint`, `UsePathStyle`, `force_path_style`.
- **Checksums** — `when_required`. New versions of AWS CLI and AWS SDKs add checksum headers to every request by default; this setting keeps them only where the S3 API requires them.

Ready-made settings for popular clients:

- Command line: **[AWS CLI](tools/aws-cli.md)**, **[s3cmd](tools/s3cmd.md)**, **[rclone](tools/rclone.md)**, **[s3fs](tools/s3fs.md)**.
- File managers: **[Cyberduck](tools/cyberduck.md)**, **[S3 Browser](tools/s3-browser.md)**, **[S3 Explorer](tools/s3-explorer.md)**.
- Programming languages: **[Python](sdk/python.md)**, **[JavaScript](sdk/javascript.md)**, **[PHP](sdk/php.md)**, **[Go](sdk/go.md)**.

> [!TIP]
> Any other library or application that supports a custom S3 endpoint also works, for example the AWS SDKs for Java and .NET, MinIO clients, or backup software with S3 support.
