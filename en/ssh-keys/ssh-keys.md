# SSH Keys

**SSH ключи** (SSH keys) stores the account's public keys. A key is selected when a server is created and installed on it: key-based login is more secure than a password.

![SSH keys](../../images/ssh-keys-list.png)

## Create a Key

If you don't have a key yet, create one on your computer (Linux, macOS, Windows 10 and later):

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

The command creates the private key `~/.ssh/id_ed25519` and the public key `~/.ssh/id_ed25519.pub`. Never share the private key.

## Add a Key

1. Open **SSH ключи** (SSH keys) and click **Добавить новый ключ** (Add new key).
2. Enter the **Название ключа** (Key name), for example `laptop`.
3. In **Публичный ключ** (Public key), paste the contents of `~/.ssh/id_ed25519.pub` or `id_rsa.pub`.
4. Click **Добавить новый ключ** (Add new key).

![Add a key](../../images/ssh-key-add.png)

The list shows the name, type and beginning of the key. The copy icon copies the key; the trash icon deletes it from the account. Deleting a key from the account doesn't remove it from servers already created.

## Use a Key

- **New server** — select the key in **SSH-ключ** (SSH key) of the server creation wizard — see **[Create a Virtual Machine](../compute/compute-instance.md)**.
- **Running server** — add the key on the **Управление** (Manage) tab — see **[Server SSH Keys](../compute/vm-settings/ssh-keys.md)**.

> [!TIP]
> **See also:**
>
> - **[Connect With SSH](../compute/connect-with-ssh.md)**
> - **[SSH Hardening](../security/ssh-hardening.md)**
