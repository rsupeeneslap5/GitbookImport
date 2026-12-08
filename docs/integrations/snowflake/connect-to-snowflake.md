---
description: >-
  This section covers how to establish your Snowflake Connection within
  SlapFive's Embedded Integration.
---

# Connect to Snowflake

To protect the security and privacy of your Seismic data, SlapFive's Embedded Integration eliminates the need for you to email or message us with your authentication credentials. You or your admin can simply connect to Snowflake right from within SlapFive. You only have to do this once and it will be used for all integration and automation scenarios. The data is encrypted and stored within the Embedded Integration.

### Before You Begin (Snowflake Admin Prerequisites)

Before connecting inside SlapFive, have your Snowflake Administrator complete the following setup steps:

1. Create a dedicated Snowflake service user: Provision a dedicated, least-privilege service account (for example, SLAPFIVE\_USER or WORKATO\_USER) rather than tying the integration to an individual employee's login.
2. Assign least-privilege permissions: Grant the user's role USAGE on the designated Virtual Warehouse, Database, and Schema, and SELECT (read-only) access on the specific table(s) or view(s) SlapFive will query.
3. Generate an RSA Key Pair (Recommended): Using OpenSSL, generate an RSA private key file (for example, rsa\_key.p8) and assign the corresponding public key to your Snowflake service user. Keep the full private key text—and the passphrase, if the key is encrypted—handy for Step 3 below.
4. Confirm network policies (if applicable): If your Snowflake account enforces IP allowlisting via Network Policies, reach out to your SlapFive Solutions Architect for the applicable Workato static IP ranges before attempting to connect.
5. Confirm SlapFive Admin access: Ensure the person entering the Snowflake credentials has Admin access to your SlapFive instance (including SSO/IdP app assignment if your organization logs into SlapFive via Okta, Microsoft Entra / MyApps, or another identity provider).
6. Confirm the connection box is provisioned: Ask your SlapFive Solutions Architect or CSM to enable the Snowflake Connection tile in your SlapFive Integrations hub.

### How to Connect

1. In SlapFive, go to the Admin menu, click Settings, and click on the Integrations sub-tab.
2. Click the Snowflake Connection box (it may be labeled \[Your Company] Snowflake Connection near the top of the list) to expand it.\
   \[Placeholder: Insert screenshot of SlapFive Settings > Integrations showing the expanded Snowflake Connection box]
3. Enter the required fields listed in the table below and click Connect.
4. Once authentication succeeds, the button changes from Connect to Disconnect and a green Connection success confirmation appears.\
   \[Placeholder: Insert screenshot of Snowflake Connection box showing green "Connection success" message and Disconnect button]

### Snowflake Connection Field Reference

| Field                  | Status   | Instructions / Where to Find It in Snowflake                                                                                                                                                                                         |
| ---------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Connection type        | Required | Leave this set to Cloud (unless your team is using an On-Premise Agent).                                                                                                                                                             |
| Authentication type    | Required | Select Key pair authentication (recommended by Snowflake and SlapFive).                                                                                                                                                              |
| Account Identifier     | Required | The unique identifier for your Snowflake account. Log into Snowflake and copy the portion of your URL before .snowflakecomputing.com (for example, myorg-analytics).                                                                 |
| Warehouse              | Required | The virtual warehouse SlapFive will use to run queries. In Snowflake, go to Admin > Warehouses to confirm the exact warehouse name.                                                                                                  |
| Database Name          | Required | The specific database SlapFive will access. In Snowflake, go to Data > Databases to confirm the exact name.                                                                                                                          |
| User Name              | Required | The dedicated Snowflake service user name created by your Snowflake Administrator (for example, WORKATO\_USER).                                                                                                                      |
| Private Key            | Required | Paste the full PEM-formatted text block from the generated private key file (for example, rsa\_key.p8), including the header and footer lines (beginning with -----BEGIN ENCRYPTED PRIVATE KEY----- or -----BEGIN PRIVATE KEY-----). |
| Private Key Passphrase | Optional | The password created when the private key was generated. Only required if your private key file is encrypted; leave blank if unencrypted.                                                                                            |
| Role                   | Optional | The specific Snowflake role governing permissions for this connection. If left blank, Snowflake uses the service user's default role.                                                                                                |
| Schema                 | Optional | The default schema within your database (for example, SLAPFIVE or PUBLIC). If left blank, the database's default schema is used.                                                                                                     |
| Database Timezone      | Required | Ensures accurate timestamp handling (a common standard value is UTC). Verify in a Snowflake worksheet using the query below.                                                                                                         |

To confirm your Snowflake account timezone, run the following SQL command in a Snowflake worksheet:

```
SHOW PARAMETERS LIKE 'TIMEZONE';
```

### Preparing Your Table or View for Sync

Once the connection is active, notify your SlapFive Solutions Architect or CSM with the following details so we can configure and test your sync automation:

* Exact object path: The full DATABASE.SCHEMA.TABLE\_OR\_VIEW name(s) SlapFive should query.
* Authoritative unique ID column: The matching key used to tie Snowflake rows to SlapFive records. For Company syncs, use the 18-character Salesforce Account ID; for Member or Activity syncs, use Email Address or CRM Contact ID.
* Table scope and row filtering: Whenever possible, filter your Snowflake table or view to include only records relevant to your SlapFive program (for example, accounts flagged for SlapFive in your CRM) rather than exposing your full CRM account table. This avoids unnecessary compute overhead and keeps queries well within Snowflake's 50,000-row single-batch query limit.
* Column list and multi-value formatting: Confirm each column name, data type, and target SlapFive field. For multi-value fields (such as Purchased SKUs or Product Suites), provide one row per account with values separated by a consistent delimiter (semicolon-delimited ; is recommended if values contain commas).
* Refresh schedule: Confirm when your Snowflake table refreshes (for example, daily at 8:00 AM Eastern) so SlapFive can schedule a single daily batch pull immediately afterward and avoid redundant queries.
* Timestamp column (only required for near real-time / incremental polling): If your use case requires polling for intraday changes rather than a once-daily batch sync, the target table must include a last-modified timestamp column (for example, LAST\_MODIFIED\_AT).

If you need to add a timestamp column for incremental polling, your Snowflake Admin can run:

```
ALTER TABLE <SCHEMA_NAME>.<TABLE_NAME>
ADD COLUMN LAST_MODIFIED_AT TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP();
```

### Reconnecting After Credential Rotation or User Expiration

Many organizations configure Snowflake service users or RSA keys to expire on a recurring schedule (such as every 90 or 120 days).

* To avoid downtime: Have your Snowflake Administrator extend the service user's expiration date before it deactivates. As long as the user does not expire and the credentials do not change, the connection inside SlapFive remains active without requiring re-authentication.
* If the user expires or credentials rotate: Once a Snowflake user deactivates or a key expires, the connection inside SlapFive enters an error state and will not automatically resume on its own when access is re-enabled in Snowflake.

To restore an expired or disconnected Snowflake connection:

1. Confirm with your Snowflake Administrator that the service user is active and obtain the current Private Key (and Private Key Passphrase, if encrypted).
2. In SlapFive, go to the Admin menu, click Settings, and click on the Integrations sub-tab.
3. Expand your Snowflake Connection box and click Disconnect.
4. Re-enter the Private Key (for security, the Private Key field is cleared when a connection is disconnected) and verify the remaining fields.
5. Click Connect and confirm the green Connection success message, then let your SlapFive Solutions Architect or Support team know so we can verify that scheduled syncs have resumed.
