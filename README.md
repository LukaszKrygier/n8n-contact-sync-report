# Contact Sync & Report

An n8n workflow that retrieves contacts from a REST API, checks them against an expected CSV file and synchronises valid records with PostgreSQL.

I built this as the first project in my automation portfolio to practise API integration, data validation, database operations, scheduled workflows and error handling. It was developed and tested on a self-hosted n8n instance running on Ubuntu with Docker and PostgreSQL.

## What it does

- Fetches contacts from the JSONPlaceholder users API and maps them to a common structure.
- Validates contact IDs, names, email addresses and company names.
- Compares valid API contacts with an expected CSV dataset and saves a discrepancy report.
- Inserts or updates valid contacts in PostgreSQL using their IDs as primary keys.
- Generates an execution summary with inserted, updated, unchanged, total checked and rejected counts.
- Retries failed API requests and stops on critical technical errors.
- Sends Telegram notifications through a separate, reusable error workflow.
- Supports manual runs and scheduled execution at 08:00, Monday to Friday (Europe/Berlin).

## Technologies

n8n, REST API, JSON, CSV, JavaScript, PostgreSQL, Docker, Ubuntu Server and Telegram Bot API.

## Workflow

```mermaid
flowchart TD
    T["Manual or scheduled trigger"] --> A["Fetch API contacts"]
    T --> C["Read and prepare expected CSV"]
    T --> D["Fetch existing DB contacts"]
    A --> V["Prepare and validate contacts"]
    V -->|Valid| X["Compare API and CSV by ID"]
    C --> X
    X --> R["Build and save CSV report"]
    V -->|Rejected| I["Add validation reasons"]
    I --> R
    V -->|Valid| W["Wait for CSV and DB data"]
    C --> W
    D --> W
    W --> B["Compare API and DB by ID"]
    B --> U["UPSERT all valid contacts"]
    U --> S["Execution summary"]
    I -->|All rejected| S
    F["Failed automatic execution"] --> E["Global Error Handler"]
    E --> N["Telegram notification"]
```

The CSV comparison reports differences from the expected dataset. The database comparison identifies new, modified and unchanged contacts before UPSERT. These are separate checks: a CSV discrepancy does not prevent an otherwise valid contact from being stored.

## Getting started

1. Set up n8n, PostgreSQL and the required file directories.
2. Create the `contact_sync` database and run [schema.sql](database/schema.sql).
3. Import both workflow JSON files, configure credentials and register the error handler.
4. Run the main workflow manually, then publish or activate it for scheduled runs.

See [setup instructions](docs/setup.md) for the full configuration.

## Example output

The [example discrepancy report](examples/contact_differences.csv) shows contacts present in the API but missing from the expected CSV, and a contact present only in the CSV.

The execution summary classifies valid contacts against the database state read before UPSERT. All valid contacts are passed to UPSERT, including unchanged contacts. The summary describes detected data changes, not the number of SQL statements executed.

## Documentation

- [Architecture and limitations](docs/architecture.md)
- [Setup and configuration](docs/setup.md)
- [Testing](docs/testing.md)

The exported workflows contain no live credentials. This project uses public demonstration data and is intended as a portfolio example, not a complete contact management system.
