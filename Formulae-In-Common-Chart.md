### File: [app/counts\count_proper_nouns.php](https://github.com/andygbannister/qurantools/tree/main/app/counts/count_proper_nouns.php)
 
**Purpose**

The provided PHP code snippet is a script that generates a web page displaying a list of proper nouns with their translations, glosses, and usage statistics. It includes features such as pagination, search functionality, and charts.

**Key Features**

* **Pagination** The page supports pagination to navigate through a large number of proper nouns.
* **Search** Users can search for specific proper nouns using the Arabic or English transliterated name.
* **Glossary** Each proper noun has a glossary entry that provides its meaning and usage examples.
* **Charts** Charts are displayed for each proper noun, showing its usage statistics over time.
* **Jeffrey Page** A link to the Jeffrey page is provided for each proper noun if it has corresponding information.

**Code Breakdown**

* The code includes necessary libraries and functions for database access, user preferences, and pagination.
* It retrieves a list of proper nouns from the database based on the user's search query.
* The results are displayed in a table, with columns for Arabic name, English transliterated name, glossary, usage count, and Jeffrey page link.
* Charts are generated using JavaScript and the Tipped.js library.
* The page includes a pagination bar and a "Back to Top" button.

**Additional Features**

* The code supports mobile devices by hiding the chart tips when necessary.
* The "Back to Top" button is positioned correctly based on the presence of the pagination bar.

**Overall, the code provides a comprehensive and user-friendly interface for browsing and searching proper nouns.**

