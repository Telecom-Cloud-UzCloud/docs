# ISO Images

An **ISO** is an installation or boot disk image. It is inserted into the server's virtual CD drive to install a system manually or boot a recovery tool.

Your ISO images are in **Образы** (Images), on the **ISO** tab. Cloud images are on the **Каталог** (Catalog) tab.

## Register an ISO

The cloud downloads the file from a link itself. The link must be **public** and **direct**: no redirects or authentication, pointing to the `.iso` file itself.

1. On the **ISO** tab, click **Добавить ISO** (Add ISO).
2. Select the **Проект** (Project) and **Регион** (Region).
3. Enter the **Ссылка на файл** (File link), **Название** (Name) and, optionally, **Описание** (Description).
4. Select the **Операционная система** (Operating system) and **Версия** (Version). Keep **Тип ОС (CloudStack)** (OS type) as **Other Linux (64-bit)** if unsure.
5. Select if needed:
   - **Образ поддерживает установку пароля** (Image supports password setup);
   - **Загрузочный** (Bootable) — a server can boot from the ISO, for example to install an OS;
   - **Разрешить скачивание** (Allow download) — the ISO can be downloaded from the cloud.
6. Click **Зарегистрировать** (Register).

![Register an ISO](../../images/iso-create.png)

The ISO appears in the list after it is downloaded. ISO storage is billed hourly.

> [!TIP]
> **See also:**
>
> - **[Images and Templates](../templates/create-templates.md)**
> - **[Console Access](../compute/console-access.md)**
