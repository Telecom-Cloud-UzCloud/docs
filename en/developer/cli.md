# CLI

**uzc** is the UzCloud command-line tool. It manages servers, disks, networks, Kubernetes clusters, load balancers and billing and works on the same API as the **[Terraform provider](terraform.md)**.

## Install

Download the archive for your platform from the **[Releases](https://github.com/Telecom-Cloud-UzCloud/uzcloud-cli/releases)** page and put `uzc` into a directory on your `PATH`.

macOS and Linux:

```bash
VERSION=1.0.3
OS=darwin      # or linux
ARCH=arm64     # or amd64
curl -LO https://github.com/Telecom-Cloud-UzCloud/uzcloud-cli/releases/download/v$VERSION/uzcloud_cli_${VERSION}_${OS}_${ARCH}.tar.gz
tar -xzf uzcloud_cli_${VERSION}_${OS}_${ARCH}.tar.gz uzc
sudo mv uzc /usr/local/bin/
uzc version
```

Windows: download `uzcloud_cli_<version>_windows_amd64.zip`, unpack it and add the folder with `uzc.exe` to `PATH`. The release also has `.deb`, `.rpm` and `.apk` packages for Debian/Ubuntu, RHEL/Fedora and Alpine.

Verify the download with the `uzcloud_cli_<version>_SHA256SUMS` file from the same release:

```bash
shasum -a 256 -c uzcloud_cli_${VERSION}_SHA256SUMS --ignore-missing
```

> [!NOTE]
> The macOS binary isn't notarized yet. If Gatekeeper blocks it, run `xattr -d com.apple.quarantine /usr/local/bin/uzc`.

## Quick Start

Issue an **[API token](api.md#api-token)** and run:

```bash
uzc init                       # saves the token and default project, region and billing cycle
uzc region list
uzc plan list                  # server plans in the default region
uzc template list
uzc ssh-key create laptop      # uploads ~/.ssh/id_ed25519.pub
uzc vm create web-1 --template ubuntu-2404 --plan optimal-line-2 --ssh-key laptop --wait
uzc vm list
```

Plans, images and other resources are given by slug from the output of the `list` commands.

## Settings

Settings are taken by priority: **flag → environment variable → profile**.

| Setting | Flag | Variable |
|---|---|---|
| API token | `--token` | `UZC_API_TOKEN` |
| API address | `--endpoint` | `UZC_API_ENDPOINT` |
| Project | `--project` | `UZC_PROJECT` |
| Region | `--region` | `UZC_REGION` |
| Cloud provider | `--cloud-provider` | `UZC_CLOUD_PROVIDER` |
| Billing cycle | `--billing-cycle` | `UZC_BILLING_CYCLE` |
| Profile | `--profile, -p` | `UZC_PROFILE` |

Variable names match the Terraform provider, so both tools can share one environment. Profiles are stored in `<user config dir>/uzcloud/config.yaml` with `0600` permissions:

```bash
uzc config set region tashkent
uzc config view
uzc init --profile staging
uzc -p staging vm list
```

## Output Format

```bash
uzc vm list -o json | jq -r '.[] | select(.state=="Running") | .slug'
uzc vm list -q | xargs uzc vm stop
```

## Commands

Full list — `uzc --help`, details — `uzc <command> --help`. Asynchronous operations accept `--wait`; destructive ones ask for confirmation unless `--yes` is passed.

For methods without a dedicated command, there is `uzc api` — with the same authorization and error handling:

```bash
uzc api GET /account/balance
uzc api POST /autoscale -d @autoscale.json
```

Completion: `uzc completion zsh|bash|fish|powershell`. Resource names are completed too, for example `uzc vm stop <TAB>`.

> [!TIP]
> **See also:**
>
> - **[API](api.md)**
> - **[Terraform](terraform.md)**
