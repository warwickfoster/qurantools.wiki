### File: [app/counts/count_all_lemmata.php](https://github.com/andygbannister/qurantools/tree/main/app/counts/count_all_lemmata.php)
 
**Purpose**

The provided code snippet is a PHP script that generates a table of lemmata (words) along with their associated statistics. The script includes features such as:

- Pagination
- Sorting options
- Action buttons for examining roots, listing exhaustively, and viewing charts
- Tooltips for displaying statistics

**Key Features**

- **Table of Lemmata** The table displays the following information for each lemma:
    - Arabic and English words
    - Root
    - Number of occurrences
    - Action buttons
- **Pagination** The script uses a pager to navigate through the list of lemmata.
- **Sorting** Users can sort the table by different fields, such as root, number of occurrences, and alphabetical order.
- **Action Buttons** The action buttons provide access to additional features, such as examining roots, listing exhaustively, and viewing charts.
- **Tooltips** Tooltips are used to display statistics when hovering over the charts icon.

**Functionality**

1. The script queries the database to retrieve a list of lemmata based on the specified sorting and filtering criteria.
2. It iterates through the results and generates a table row for each lemma.
3. The table rows include the necessary statistics and action buttons.
4. The script also includes a page navigator to allow users to navigate through the list of lemmata.

**Usage**

This script can be used by language learners, educators, or researchers to:

- Identify and learn new vocabulary
- Understand the structure and function of words
- Visualize the relationships between words

**Additional Notes**

- The code assumes that the necessary database tables and functions are available.
- The script uses third-party libraries such as Tipped and Colorbox.
- The specific design and functionality of the script can be customized as needed.

