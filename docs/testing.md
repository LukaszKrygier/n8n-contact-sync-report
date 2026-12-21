# Testing

The following scenarios were tested during development on a self-hosted n8n instance. These were practical workflow execution tests, not an automated test suite. No additional test results are claimed here.

| Scenario | What was checked |
| --- | --- |
| Initial database insertion | Valid contacts can be inserted into the contacts table. |
| Existing contact updates | Changed contact fields can be updated by ID. |
| Duplicate prevention | Repeated UPSERTs do not create duplicate database IDs. |
| Empty database handling | The workflow handles an empty contacts table. |
| New contact detection | A valid API ID not in the database is counted as inserted. |
| Modified contact detection | A valid API contact with changed fields is counted as updated. |
| Unchanged contact detection | Matching database values are counted as unchanged. |
| Invalid email rejection | A contact with an invalid email is rejected. |
| Missing company rejection | A contact with a missing company is rejected. |
| Mixed valid and invalid contacts | Valid records are processed and invalid records are rejected. |
| All contacts invalid | The summary is generated without UPSERTing invalid contacts. |
| Failed API request | The workflow fails when the API request cannot succeed. |
| Automatic API retries | Failed API requests are retried. |
| Missing CSV file | The workflow fails when the required input file is missing. |
| Database connection failure | A database connection failure stops execution. |
| Automatic Telegram error notification | A failed automatic execution triggers the configured Telegram notification. |
| Successful scheduled execution | The workflow runs on its configured schedule. |

## Reproducing a normal run

Use the supplied expected CSV, the configured API endpoint and a test database. Run the workflow manually and inspect the output of the summary node, the report file and the database:

```sql
SELECT id, name, email, company
FROM public.contacts
ORDER BY id;
```

Run the same input again to check that unchanged contacts are classified correctly and no duplicate IDs are created.

The [sample report](../examples/contact_differences.csv) is from a successful execution. It is an example of the report format, not a record of all the tests above.

For failure scenarios, use a test instance or temporary test configuration. Restore the original settings after testing. Test Telegram alerts through an automatic execution with the Global Error Handler registered; a manual execution will not automatically invoke it.
