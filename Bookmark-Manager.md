### File: [app/admin/parsing_tagger.php](https://github.com/andygbannister/qurantools/tree/main/app/admin/parsing_tagger.php)
 
**Purpose**

The parsing tagger tool is designed to facilitate the creation and management of parsing data for the Quran. It allows users to easily tag suras and perform various operations related to parsing.

The provided code snippet presents a web application's user interface for a parsing tagger tool. It allows users to perform the following actions:

**Wipe All Parsing Data** Clears all existing parsing data from the `QURAN-FULL-PARSE` table.

**Add Intertextuality Counts to Parsing Table** Calculates and adds intertextuality counts to the parsing table.

**Reload This Page** Refreshes the current page.

**Tag Suras** Allows users to specify a range of suras and rebuild the parsing data for those suras.

**Features**

- **Interactive Interface** The user interface provides buttons and input fields for users to interact with the tool.
- **Confirmation Dialogs** The tool prompts users for confirmation before performing sensitive actions like wiping data or tagging suras.
- **Data Validation** The form input fields ensure that users enter valid sura numbers.
- **Redirection** After certain actions, the tool redirects the user to a designated page.

**Usage**

1. Users can click the buttons to perform the specified actions.
2. The tool will display a confirmation message before executing the action.
3. After successful execution, the tool will redirect the user to the specified page.

**Additional Notes**

- The code assumes the existence of a database table named `QURAN-FULL-PARSE`.
- The `db_return_one_record_one_field()` function is not defined in the provided code.
- The `redirect` variable is used to store the URL for redirection.

