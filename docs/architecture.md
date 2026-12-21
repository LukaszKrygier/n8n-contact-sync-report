# Architecture

The main workflow reads three sources: a REST API, an expected CSV file and the existing contacts in PostgreSQL. Both triggers start those three paths. The diagram in the [README](../README.md#workflow) shows the main branches.

## Validation

The API source is JSONPlaceholder's `/users` endpoint. The preparation node maps the response to four fields: numeric `id`, `name`, `email` and `company` (from `company.name`).

The validation node checks for a non-empty numeric ID, a non-empty name and company, and an email matching a basic regular expression. It trims strings for the validation checks. Contacts that fail are marked as `invalid` with a reason and are not passed to the database UPSERT.

Validation checks whether an API record may be processed. It does not check whether the contact exists in the CSV or database.

## CSV comparison

The expected CSV is parsed and mapped to the same four fields. The Compare Datasets node uses `id` to match valid API records to expected records.

| Status | Meaning |
| --- | --- |
| `missing_from_expected_csv` | Valid API contact has no matching ID in the CSV. |
| `missing_from_valid_api_contacts` | Expected contact has no matching ID among valid API contacts. |
| `difference` | A matched ID has different field values. One row is built per differing field. |
| `invalid` | An API contact failed validation. |
| `no_issues` | No discrepancies or invalid records were found. |

Matching contacts are marked internally and filtered from the report. The report merges comparison results with rejected contacts and is saved to `/home/node/.n8n-files/reports/contact_differences.csv`. The output columns can include contact details, differing field values or validation reasons depending on the report contents.

The supplied example report contains seven API-only records (IDs 4–10) and one CSV-only record (ID 99). The CSV is a reference for reporting, not the source of truth for database writes.

## Database comparison and UPSERT

The database branch waits for the expected CSV and existing PostgreSQL contacts. It reads all existing rows and compares each valid API contact with its database counterpart by ID. The code counts a contact as new if no matching ID exists, modified if name, email or company differs, and unchanged otherwise. Empty database output is handled by excluding the placeholder item without an ID.

All valid contacts are then passed to the PostgreSQL UPSERT node, which matches on `id`. The primary key prevents duplicate IDs. A CSV-only contact is not inserted just because it is in the reference file.

After UPSERT, the summary node returns:

| Field | Meaning |
| --- | --- |
| `inserted` | Valid API contacts not found in the pre-UPSERT database snapshot. |
| `updated` | Valid API contacts with changed database field values. |
| `unchanged` | Valid API contacts whose database field values match. |
| `total_checked` | Number of contacts returned by the API. |
| `rejected` | Number of API contacts that failed validation. |

The counts come from the comparison before the write, not from PostgreSQL's affected-row counts. All valid records are processed by UPSERT, even when their values have not changed. If all API contacts are rejected, the workflow uses a separate path to generate the summary without a database write.

## Error handling and scheduling

The HTTP Request node has Retry on Fail enabled, with a five-second wait between attempts. Other critical node errors use n8n's default stop-on-error behavior.

The separate Global Error Handler uses an Error Trigger and Telegram node. When registered as the main workflow's error workflow, it receives failed automatic executions and sends the workflow name, failed node, error message and execution ID. Rejected contact data is a handled validation outcome, not a technical failure.

The main workflow supports a manual trigger and a schedule trigger using `0 8 * * 1-5` with the workflow timezone set to Europe/Berlin.

## Known limitations

- The API provides demonstration data. There is no pagination or support for other API response formats.
- The validation rules are basic. They do not prove email deliverability, enforce positive integer IDs explicitly or normalise whitespace in stored values.
- The expected CSV is assumed to have the correct columns and compatible IDs.
- The database comparison loads all existing contacts and is intended for small datasets. Summary counts are based on a snapshot rather than database-confirmed change counts.
- Contacts missing from the API are not deleted from PostgreSQL. The database is updated only with valid incoming records.
- Duplicate prevention is by contact ID, not by email or company.
- The report uses a fixed filename and is overwritten on subsequent report writes. There is no built-in reporting history.
- The database write and CSV output are separate operations, not a single transaction. A technical failure stops execution but does not roll back completed work.
- Telegram alerts depend on the configured bot, chat and n8n error-workflow behavior. Manual executions do not invoke the error workflow automatically.
