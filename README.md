# LDAP Query

LDAP Query is a Windows utility that reads a list of identifiers from a text file, looks up each person in an LDAP directory, and appends selected attributes to the original columns.

**Use this application as an example to adapt for your own LDAP environment.** The original implementation was written for GM’s GPLDv2 directory. Its server settings, account names, and lookup rules are specific to that environment.

**Version 1.9.3** · April 28, 2020 · Written by Greg Webb

## Requirements

- A Windows computer that permits HTML Applications (`.hta`) and VBScript, with the ADSI OLE DB provider (`ADsDSOObject`) available.
- Authorized access to your LDAP directory and permission to read the attributes you need.
- Write access to the folder containing your input file.

## Adapting the application to your directory

Before running a query, open `Ldap-Query.hta` in a text editor and review these settings with your directory administrator.

| Setting | What to adapt |
| --- | --- |
| Connection | Replace the GPLDv2 environment names, hostnames, ports, and search base with your directory’s settings. |
| Authentication | Update the Bind ID format and sign-in method to match your organization’s requirements. |
| Lookup keys | Map email and employee identifiers to your directory’s attributes. Update **Auto Detect** to recognize your identifier formats. |
| Returned attributes | Replace GM-specific fields with attributes your directory provides. Update the selections marked with an asterisk. |

Test with a small file of known records and verify the results before processing a larger list.

## Getting started

1. Save [Ldap-Query.hta](./Ldap-Query.hta) and [Ldap-Query.ico](./Ldap-Query.ico) in the same folder. No build or installer is required.
2. Double-click **Ldap-Query.hta**.
3. Choose the LDAP environment you configured.
4. If you retained the original sign-in form, clear **Use System ID** and enter your Bind ID and password in the format your directory requires.

> [!IMPORTANT]
> **Use System ID** is checked by default. It reads credentials from the application file, which ships with placeholders. It does not use your Windows sign-in. Keep real credentials and directory exports out of version control.

## Example query

This example uses the original GM field names. Substitute the corresponding fields from your directory.

Suppose you have a list of email addresses and request numbers. You want to add the full name and GMID for each person while keeping the request numbers.

Save this fictional example as `requests.csv`. For a live lookup, substitute addresses you are authorized to query.

```csv
Email,Request
alex@example.com,R-101
sam@example.com,R-102
```

1. Leave **Query Key** set to **Auto Detect**.
2. Set **Input Column Delimiter** to **Comma**, check **Input File Has Headers**, and browse to `requests.csv`.
3. Set **Output Column Delimiter** to **Comma**. The default is **Tab**, even for a file named `.csv`.
4. Under **Attributes**, hold **Ctrl** and click **uid (GMID)** and **cn (Full Name)**.
5. Check the **Output File** path. **An existing file at that path will be overwritten when the query starts.**
6. Click **Run Query**. After the completion message, click **Open** to view `requests_Output.csv` in the default application for CSV files.

Illustrative output with one match and one unmatched address:

```csv
Email,Request,uid,cn
alex@example.com,R-101,alex01,Alex Morgan
sam@example.com,R-102,,
```

## Choosing a lookup key

In the original GPLDv2 implementation, the first column contains the lookup value. **Auto Detect** evaluates each row separately, so a single file can contain different types of identifiers.

| First matching condition | Query key | LDAP attribute |
| --- | --- | --- |
| Contains `@` | Email Address | `mail` |
| Otherwise, exactly nine characters long | GMIN | `gmUniqueIdentifier` |
| Any other nonempty value | GMID | `uid` |

The length check includes letters. If your file contains nine-character GMIDs, choose **GMID** explicitly.

## File formats and results

- **Input** accepts plain text regardless of extension. Select **None** for one lookup value per line. For multiple columns, choose comma, semicolon, pipe, tilde, or tab.
- **Quoted fields** need care. The application removes double quotes before splitting each line. If a field contains a comma, use a different delimiter such as a tab.
- **Headers** always appear in the output. If the input has no header row, the application uses `Column_1`, `Column_2`, and so on, followed by the selected LDAP attribute names.
- **Attributes** include 34 choices. **Select Key Attributes** selects the commonly used fields marked with an asterisk. **Select All** and **Deselect All** change the entire selection.
- **Results** use the first matching directory entry. An empty lookup key or an unmatched value leaves the appended fields blank and preserves the input columns.
- **Output** goes beside the input file with `_Output` added before the original extension. The output delimiter is independent of the input delimiter.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The application does not launch | Confirm that your Windows environment permits HTA and VBScript execution. |
| The query fails to connect | Verify network access, the selected environment, and the full Bind ID. Check whether **Use System ID** is still selected. |
| An expected match is missing | Check the first column for extra spaces and verify the query key. If the first data row is missing, check **Input File Has Headers**. |
| All output appears in one spreadsheet column | Import the file using the selected output delimiter, or choose **Comma** when creating a CSV file. |
