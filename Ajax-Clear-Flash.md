### File: [app/browse_root_usage.php](https://github.com/andygbannister/qurantools/tree/main/app/browse_root_usage.php 
 
**Code Analysis**

The code snippet you provided generates an HTML table that displays statistics related to the use of root words in the Quran. The table includes data for all suras, as well as for suras categorized as Meccan or Medinan. The table also shows the number of unique root words used, the percentage of unique root words, and the number of hapax root words (root words used only once).

**Data Calculation**

The code uses the `db_return_one_record_one_field()` function to retrieve the necessary data from a database. The calculations for each category are performed using formulas that take into account the total number of verses, unique root words, and hapax root words.

**Table Structure**

The HTML table has the following structure:

| Category | Total Root Words | Unique Root Words | Unique Root Word Percentage | Highest Percentage | Hapax Root Words | Hapax Root Word Percentage |
|---|---|---|---|---|---|---|
| All Suras | ... | ... | ... | ... | ... | ... |
| Meccan Suras | ... | ... | ... | ... | ... | ... |
| Medinan Suras | ... | ... | ... | ... | ... | ... |

**Features**

- Tipped.js is used to provide tooltips for the chart elements.
- The table is styled using CSS.

**Usage**

The code appears to be part of a web page or application that displays Quranic statistics. The table can be used by users to explore the root word usage in different categories.

**Possible Applications**

- Educational resources for understanding Quranic terminology
- Quranic research and analysis
- Islamic studies

**Additional Notes**

- The code assumes that the necessary database tables and functions are available.
- The specific values and calculations may vary depending on the data source and implementation.

