# Account Settings

**Настройки** (Settings) opens from the user menu at the bottom of the left panel. It has five tabs: **Профиль** (Profile), **Безопасность** (Security), **Команда** (Team), **Реквизиты** (Company details) and **Журнал действий** (Activity log).

## Profile

The **Профиль** (Profile) tab shows personal details, role, account number (CRN) and last login time.

![Profile](../../images/settings-profile.png)

- **Имя** (Name) is visible to team members and in the activity log. Change it and click **Сохранить** (Save).
- **Почта** (Email) is the account login. It is changed through **[support](../support/support.md)**.
- **Язык** (Language) — the language of the console interface and platform emails. It changes immediately.
- **SSH-ключи** (SSH keys) — a link to the keys section — see **[SSH Keys](../ssh-keys/ssh-keys.md)**.

## Security

![Security](../../images/settings-security.png)

### Password

Enter the **Текущий пароль** (Current password), the **Новый пароль** (New password — at least 8 characters: a digit, a lowercase and an uppercase letter, a special character) and repeat it. Click **Сменить пароль** (Change password).

### Two-Factor Authentication

When you sign in with a password, the platform also asks for a code sent to your email. Click **Включить 2FA** (Enable 2FA) and confirm with the code from the email.

### API Token

A personal API access token gives the same rights as your account. Click **Включить доступ по API** (Enable API access) to issue a token. Keep it like a password; if it leaks, reissue the token or turn off API access. To work with the API, CLI and Terraform, see **[Developer Tools](../developer/api.md)**.

## Team

To let colleagues work with resources without sharing a password, add them as account users.

![Team](../../images/settings-team.png)

### Add a User

1. Click **Добавить пользователя** (Add user).
2. Enter the **Имя** (Name) and **Почта** (Email).
3. Select the **Роль** (Role) — a set of permissions.
4. Select the **Проекты** (Projects): the user sees only resources of the selected projects.
5. Keep **Пусть пользователь сам задаст пароль по ссылке из письма** (Let the user set a password via the email link) selected and click **Добавить пользователя** (Add user).

![Add a user](../../images/settings-team-add.png)

### Roles

The built-in roles — **Owner**, **Service Administrator** (manage all services) and **Service Viewer** (view only) — can't be changed. To set your own permissions, click **Создать роль** (Create role), enter the **Название** (Name) and **Описание** (Description) and select **Разрешения** (Permissions) per service: **Read** or **Manage**.

![Create a role](../../images/settings-role-create.png)

## Company Details

The **Реквизиты** (Company details) tab holds company data: name, phone, address, billing recipient and email, website and tax ID (INN). This data goes into invoices and acts — check it before paying and click **Сохранить** (Save).

![Company details](../../images/settings-company.png)

## Activity Log

The **Журнал действий** (Activity log) tab collects actions of account users on resources and settings: creation, changes and deletion. Click **Обновить** (Refresh) to load new entries. Events of a single server are also shown on its **Активность** (Activity) tab — see **[VM Activity Logs](../compute/vm-activity-logs.md)**.

![Activity log](../../images/settings-activity.png)

> [!TIP]
> **See also:**
>
> - **[Account Security](../security/account-security.md)**
> - **[Billing and Balance](../billing/billing-summary.md)**
