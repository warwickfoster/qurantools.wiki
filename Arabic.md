### File: [app/zeitgeist.php](https://github.com/andygbannister/qurantools/tree/main/app/zeitgeist.php)
 
**Purpose**

The provided PHP code displays a table and chart of Sura browsing statistics. The table shows the number of times each Sura has been browsed or accessed, while the chart visualizes this data as a column graph.

**Features**

- Sorts Sura data by Suras, times accessed, or a combination of both.
- Displays data as a table or chart.
- Includes pagination for navigating through the results.

**Sorting and Filtering**

- Users can sort the table by Suras in ascending or descending order.
- They can also sort by the number of times accessed in ascending or descending order.

**Data Visualization**

- The chart shows the number of times each Sura has been accessed on the y-axis.
- The x-axis displays the Sura numbers.
- The colors of the chart bars correspond to the provenance of the Suras (Meccan or Madinan).

**Pagination**

- The code does not include pagination functionality.

**Database Interaction**

- The code interacts with a database to retrieve the Sura browsing statistics.
- The `db_query()` function is used to execute SQL queries.
- The `db_rowcount()` and `db_return_row()` functions are used to navigate and retrieve data from the database.

**Output**

- The code generates an HTML page with a table and chart displaying the Sura browsing statistics.
- The table and chart update based on the user's sorting and filtering preferences.

**Additional Notes**

- The code requires the `fusioncharts` JavaScript library for the chart visualization.
- The `library/config.php` and `library/functions.php` files are assumed to be included for database connection and other functions.
- The `auth/auth.php` file is not included in the code snippet, but it is likely responsible for user authentication.

