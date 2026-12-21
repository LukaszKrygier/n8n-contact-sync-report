# Workflow architecture

Both the manual trigger and schedule trigger start three paths: fetching API contacts, reading the expected CSV and reading existing records from PostgreSQL. The [workflow screenshot](../README.md) shows how the paths connect.

## Validation

The default source is the JSONPlaceholder `/users` endpoint. **Normalize API Contacts** maps the response to four fields: numeric `id`, `name`, `email` and `company` (from `company.name`).

Validation checks for a non-empty numeric ID, a non-empty name and company, and an email matching a basic regular expression. It trims strings for these checks. Rejected contacts are marked as `invalid` with a reason and are not written to PostgreSQL.

Validation is separate from checking whether an ID exists in the CSV or database.

## CSV comparison and discrepancy report

The expected CSV is mapped to the same four fields. The Compare Datasets node matches it with valid API contacts by ID.

| Status | Meaning |
| --- | --- |
| `missing_from_expected_csv` | Valid API contact has no matching ID in the CSV. |
| `missing_from_valid_api_contacts` | Expected contact has no matching ID among valid API contacts. |
| `difference` | Matched contact has different field values. One row is built per differing field. |
| `invalid` | API contact failed validation. |
| `no_issues` | No discrepancies or invalid records were found. |

The comparison results and rejected contacts are merged. **Filter Discrepancy Report Rows** removes matched contacts before the remaining rows are converted to CSV. If there are no issues, it produces a `no_issues` row.

The report is saved to `/home/node/.n8n-files/reports/contact_differences.csv`. Columns can vary depending on whether rows contain contact details, different field values or validation reasons.

The [example report](../examples/contact_differences.csv) contains seven API-only records (IDs 4–10) and one CSV-only record (ID 99). The CSV is used for reporting and does not determine which valid contacts are stored.

## Database comparison and UPSERT

The database branch waits for the expected CSV and existing PostgreSQL contacts. It reads all existing rows and compares each valid API contact with its database counterpart by ID. A contact is new if no matching ID exists, modified if name, email or company differs, and unchanged otherwise. When the database is empty, the code ignores the placeholder item without an ID.

All valid contacts are passed to the PostgreSQL UPSERT node. It matches records by `id`, and the primary key prevents duplicate IDs. CSV-only contacts are not inserted.

The execution summary contains:

| Field | Meaning |
| --- | --- |
| `inserted` | Valid API contacts not found in the database before UPSERT. |
| `updated` | Valid API contacts whose database values differ. |
| `unchanged` | Valid API contacts whose database values match. |
| `total_checked` | Number of contacts returned by the API. |
| `rejected` | Number of API contacts that failed validation. |

The first three counts come from the comparison before the write, not PostgreSQL affected-row counts. UPSERT processes all valid contacts, including unchanged contacts. If every API contact is rejected, a separate branch generates the summary without a database write.

## Error handling and scheduling

The HTTP Request node retries failed requests with a five-second wait between attempts. Other critical node errors use n8n's default stop-on-error behavior.

The Global Error Handler is a separate workflow with an Error Trigger and Telegram node. Once registered, it sends the workflow name, failed node, error message and execution ID for failed automatic executions. Invalid contact data is a handled validation outcome, not a technical failure.

The main workflow has a manual trigger and a schedule trigger using `0 8 * * 1-5` with the timezone set to Europe/Berlin.

## Known limitations

- The default API provides demonstration data. There is no pagination or automatic support for other response formats.
- Validation does not verify email deliverability, explicitly enforce positive integer IDs or trim stored field values.
- The expected CSV must contain the correct columns and compatible IDs.
- The database comparison reads all existing contacts and is suited to small datasets. Summary counts come from that read, not confirmed database change counts.
- Contacts missing from the API are not deleted from PostgreSQL. Duplicate prevention is by ID, not email or company.
- Each report write uses the same filename. There is no built-in reporting history.
- The database write and CSV output are separate operations. A failure stops execution but does not roll back completed work.
- Telegram alerts require a working bot, chat and error workflow configuration. Manual runs do not automatically invoke the error handler.
