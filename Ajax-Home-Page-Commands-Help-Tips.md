### File: [app/browse_sura.php](https://github.com/andygbannister/qurantools/tree/main/app/browse_sura.php)
 
**Purpose**

The provided code snippet is a PHP script that generates a table of data on the number of suras, verses, words, formulae, and their distribution between Mecca and Medina.

**Key Features**

- **Data Retrieval** The script retrieves data from a database using the `db_query()` function.
- **Table Creation** The data is displayed in a table with columns for suras, verses, words, formulae, and their locations.
- **Data Aggregation** The script calculates the total number of suras, verses, words, formulae, and their distribution between Mecca and Medina.
- **Tooltip Integration** The script uses the Tipped.js library to provide tooltips for the data cells.

**Code Breakdown**

- The script includes necessary files for database connection, header, and footer.
- It queries the database to retrieve data about suras, verses, words, formulae, and their locations.
- The data is then iterated over to create table rows.
- The total number of suras, verses, words, formulae, and their distribution are calculated.
- The table footer displays the total values.
- The script uses JavaScript to initialize the Tipped.js library for tooltips.

**Usage**

This script can be used to display a summary of the distribution of suras, verses, words, formulae, and their locations between Mecca and Medina.

**Example Output**

The script will generate a table with the following columns:

- Sura
- Verses
- Words
- Formulae
- Location (Mecca or Medina)

**Additional Notes**

- The script assumes that the necessary database tables and fields are already created.
- The `SHOW` variable is not defined in the code snippet, so its purpose is not clear.
- The script does not include any error handling or validation.

