### File: [app/counts\count_root_position.php](https://github.com/andygbannister/qurantools/tree/main/app/counts/count_root_position.php)
 
**Purpose**

The provided PHP code displays a table of root positions and their statistics, along with a page navigator.

**Table**

* The table includes the following columns:
    * Root position
    * Count
    * Count First
    * Percentage First
    * Count Middle
    * Percentage Middle
    * Count Last
    * Percentage Last
* The data is filtered by the `$filter_root_count` variable.
* The table also includes a row with totals for all roots with a count greater than or equal to `$filter_root_count`.

**Page Navigator**

* The page navigator displays the current page and the total number of pages.
* Users can navigate between pages using the links provided.

**Code Functionality**

* The code uses the `db_` functions to query the database and retrieve the necessary data.
* The `print_page_navigator()` function is used to generate the page navigator.
* The `move_back_to_top_button()` function is used to adjust the position of the "Back to Top" button.

**Additional Features**

* Tooltips are provided for the chart elements.
* The table is styled using CSS.

**Overall Functionality**

The page provides a comprehensive overview of root positions and their statistics, with features that enhance user navigation and interaction.

