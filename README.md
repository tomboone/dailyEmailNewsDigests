# Daily Email News Digests

An Azure Function App that fetches RSS feeds on a schedule and sends a daily email digest with the latest articles, grouped by category.

## Features

* **RSS Feed Aggregation:** Fetches and parses RSS feeds every 5 minutes, storing articles in Azure Table Storage.
* **Daily Digest Email:** Sends a single styled HTML email per recipient with articles grouped into sections by category.
* **Deduplication:** Articles are deduplicated by URL, so the same article from multiple fetches is only included once.
* **Automatic Cleanup:** Items older than 7 days are automatically removed from storage.
* **Configurable:** Feed sources, categories, schedules, and email settings are all configurable.
* **Infrastructure as Code:** Azure resources managed with OpenTofu (Terraform-compatible).

## Architecture

Two Azure Functions timer triggers:

* **`fetch_rss_feeds`** — Runs every 5 minutes. Parses RSS feeds defined in `feeds.json` and upserts new articles into Azure Table Storage.
* **`digest_email`** — Runs daily at 10:00 AM. Queries articles from the last 24 hours, builds a styled HTML email, and sends it via SMTP.

## Getting Started

### Prerequisites

* Python 3.12
* [uv](https://docs.astral.sh/uv/) for dependency management
* [Azure Functions Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local)
* [Azurite](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite) for local Azure Storage emulation
* [OpenTofu](https://opentofu.org/) for infrastructure management
* [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) for authentication

### Installation

1. **Clone the repository:**
    ```bash
    git clone https://github.com/tomboone/dailyEmailNewsDigests.git
    cd dailyEmailNewsDigests
    ```

2. **Install dependencies:**
    ```bash
    uv sync
    ```

3. **Install pre-commit hooks:**
    ```bash
    uv run pre-commit install
    ```

4. **Configure local settings:** Create a `local.settings.json` file in the project root (ignored by Git):
    ```json
    {
      "IsEncrypted": false,
      "Values": {
        "AzureWebJobsStorage": "UseDevelopmentStorage=true",
        "FUNCTIONS_WORKER_RUNTIME": "python",
        "WEBSITE_TIME_ZONE": "America/New_York",
        "SENDER": "sender@example.com",
        "SMTP_SERVER": "smtp.example.com",
        "SMTP_USER": "your_smtp_user",
        "SMTP_PWD": "your_smtp_password",
        "SMTP_PORT": "587",
        "AZURE_STORAGE_CONNECTION_STRING": "UseDevelopmentStorage=true",
        "DIGEST_NAME": "Racing News Digest"
      }
    }
    ```

### Running Locally

1. **Start Azurite** (required for Table Storage and timer trigger scheduling):
    ```bash
    azurite
    ```

2. **Start the Function App:**
    ```bash
    func start
    ```

### Development

```bash
uv run pytest              # Run tests
uv run ruff check --fix    # Lint and auto-fix
uv run ruff format         # Format code
uv run pyright             # Type check
```

## Infrastructure

Azure resources are defined in `infra/` using OpenTofu (Terraform-compatible HCL). Manages the resource group, storage account, Key Vault, and Function App. References a pre-existing App Service Plan.

Secrets are stored in Azure Key Vault and referenced by the Function App using [Key Vault references](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references).

### Setup

```bash
az login
cd infra
tofu init \
  -backend-config="resource_group_name=<state-rg>" \
  -backend-config="storage_account_name=<state-storage>" \
  -backend-config="container_name=<state-container>" \
  -backend-config="key=dailyemailnewsdigests.tfstate"
tofu plan
tofu apply
```

State is stored in a pre-existing Azure Storage account.

## Deployment

CI (`.github/workflows/ci.yml`) calls the shared `neuroticsasquat-ch/workflows` Python workflow — ruff,
pyright and pytest, with the test env from `.github/ci/env` — on every PR, plus an
`infra` job: `tofu fmt -check`, `tofu init -backend=false -lockfile=readonly` and `tofu validate`. Its
`ci` job is the one required check. On push to `main` the checks are skipped and only `ci` runs.

When `ci` succeeds on a push to `main`, the deploy workflow runs in two stages:

1. **OpenTofu** — `tofu plan` and `tofu apply` (authenticated via OIDC)
2. **Deploy** — exports `requirements.txt` from `uv.lock`, deploys to Azure Functions (authenticated via OIDC)

### Dependency updates

Dependabot opens its weekly PRs (Saturday 09:00 ET) against `updates/dependencies`.
`.github/workflows/dependencies.yml` auto-merges them once `ci` is green, keeps that branch synced with
`main`, and promotes it to `main` inside the Saturday window. Majors, red CI and conflicts are held for a
person.

Dependabot bumps provider constraints in `infra/` but can't refresh `infra/.terraform.lock.hcl`, whose
entries are keyed to `registry.opentofu.org`. `.github/workflows/tofu-lock.yml` regenerates it on
Dependabot's PR and pushes it back as the automation app, so `ci` reruns on the new head. A provider
bump the config doesn't survive then fails `ci`'s `infra` job and is left for a person. When you change
`infra/` yourself, run `tofu init -upgrade` and commit the lock file.

### GitHub Secrets

| Secret | Purpose |
|---|---|
| `AZURE_CLIENT_ID` | OIDC app registration client ID |
| `AZURE_TENANT_ID` | Azure AD tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription ID |
| `TF_STATE_RESOURCE_GROUP` | Resource group for OpenTofu state storage |
| `TF_STATE_STORAGE_ACCOUNT` | Storage account for OpenTofu state |
| `TF_STATE_CONTAINER` | Blob container for OpenTofu state |
| `AUTOMATION_APP_PRIVATE_KEY` | Automation app key for `dependencies.yml` and `tofu-lock.yml`. Needed in **both** the Actions and the Dependabot secret stores: a run Dependabot triggers only sees the latter |

## Configuration

### Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `SENDER` | Yes | — | "From" email address |
| `SMTP_SERVER` | Yes | — | SMTP server hostname |
| `SMTP_USER` | Yes | — | SMTP username |
| `SMTP_PWD` | Yes | — | SMTP password |
| `AZURE_STORAGE_CONNECTION_STRING` | Yes | — | Azure Table Storage connection string |
| `SMTP_PORT` | No | `587` | SMTP server port |
| `DIGESTS_NCRON` | No | `0 0 10 * * *` | Digest email schedule (NCronTab) |
| `RSS_FETCH_NCRON` | No | `0 */5 * * * *` | RSS fetch schedule (NCronTab) |
| `DIGEST_NAME` | No | `News Digest` | Email subject and heading |
| `WEBSITE_TIME_ZONE` | No | UTC | Timezone for schedules (e.g., `America/New_York`) |

In production, required variables are managed via Azure Key Vault references (configured in `infra/function_app.tf`).

### Feed Configuration

RSS feeds are configured in `src/dailyemailnewsdigests/feeds.json`. Each category contains a list of feed sources with a display name and URL.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

Copyright (c) 2025 Tom Boone.
