# API

All console features are available through the UzCloud REST API: servers, disks, networks, Kubernetes, load balancers, backups, billing and more. The **[CLI](cli.md)** and the **[Terraform provider](terraform.md)** work on the same API.

## API Documentation

| Specification | What it covers |
|---|---|
| **[Cloud](https://api.uzcloud.uz/api/docs/nimbo)** | servers, disks, snapshots, backups, networks, VPC, VPN, Kubernetes, load balancers, billing, projects, profile |
| **[Object storage](https://api.uzcloud.uz/api/docs/ceph)** | creating storages, buckets and access keys |

The documentation is published in Swagger UI: it lists methods, parameters and response examples, and you can run a request right from the page — click **Authorize** and paste the token.

To work with files in buckets, use the S3 API — see **[Connect via S3](../object-storage/connection.md)**.

## API Token

All tools act on behalf of your account with a personal API token.

1. Open **Настройки** (Settings) → the **Безопасность** (Security) tab.
2. In **API-токен** (API token), click **Включить доступ по API** (Enable API access) and copy the token.

![API token](../../images/settings-security.png)

> [!IMPORTANT]
> - The token has the same rights as your account. Keep it like a password: in a secrets manager or an environment variable, not in code.
> - The token has an expiry date. If requests that used to work start returning `401 Unauthorized`, reissue the token.

## Requests

- API address: `https://api.uzcloud.uz/api`.
- Authorization: the `Authorization: Bearer <token>` header.
- Format: JSON, the `Accept: application/json` header.

List servers:

```bash
export UZC_API_TOKEN=<token>

curl -s https://api.uzcloud.uz/api/virtual-machines \
  -H "Authorization: Bearer $UZC_API_TOKEN" \
  -H "Accept: application/json"
```

All responses have the same structure: `status` (`Success` or `Error`), `message` and `data` with the result.

```json
{"status": "Error", "message": "Unauthenticated.", "data": null}
```

Resources are addressed by **slug** — a short name from the API response, for example `/virtual-machines/demo-web-01`.

## Asynchronous Operations

Many requests — creation, deletion, plan changes — only start an operation in the cloud. The response comes immediately, and the resource changes some time later. To wait for the result, poll the resource state. The CLI and Terraform do this for you.

> [!TIP]
> **See also:**
>
> - **[CLI](cli.md)**
> - **[Terraform](terraform.md)**
