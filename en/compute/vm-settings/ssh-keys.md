# Server SSH Keys

The key selected when the server was created is already installed on it. The cloud can't add a key to a running server, so a new key is added inside the server itself — to the `~/.ssh/authorized_keys` file. This is done without downtime.

1. On the server page, open the **Управление** (Manage) tab.
2. In **SSH-ключи** (SSH keys), select a key from **Ключи аккаунта** (Account keys) and click **Добавить ключ на сервер** (Add key to server).

![SSH keys and firewall](../../../images/vm-tab-manage-2.png)

Account keys are stored in **SSH ключи** (SSH keys) — see **[SSH Keys](../../ssh-keys/ssh-keys.md)**.

> [!TIP]
> **See also:**
>
> - **[Server Management](settings.md)**
> - **[SSH Hardening](../../security/ssh-hardening.md)**
