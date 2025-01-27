### File: [app/counts\count_verbs.php](https://github.com/andygbannister/qurantools/tree/main/app/counts/count_verbs.php 
 
**Purpose**

The provided code snippet is a PHP script that generates a table displaying information about verbs and their associated root words.

**Key Features**

* **Data Retrieval** The script retrieves verb and root data from a database using a SQL query.
* **Data Filtering** The results can be sorted by different criteria (e.g., root, verb).
* **Data Visualization** The data is displayed in a table with columns for root, verb, person, number, mood, tense, and other attributes.
* **Navigation** The script includes pagination to navigate through the results.
* **Charts** Users can access interactive charts displaying the distribution of verbs by root.
* **Tooltip** The script uses the Tipped library to provide tooltips for charts.
* **Back to Top Button** A button is provided to scroll the page back to the top.

**Functionality**

* The script first establishes a database connection and executes a SQL query to retrieve the verb and root data.
* It then iterates through the results and builds a HTML table with the necessary columns.
* For each row, the script displays the verb and root information along with other attributes.
* It also provides links to charts and a tooltip for the charts.
* The script includes a pagination mechanism to navigate through the results.

**Code Structure**

The script is divided into sections, including:

* Database connection and query
* Data retrieval and filtering
* Table generation
* Page navigation
* Footer

**Additional Features**

* The script can be customized to include additional columns or filters.
* The charts can be customized to display different metrics.
* The back to top button can be styled and positioned differently.

**Overall, the script provides a comprehensive and visually appealing way to display and analyze verb data.**

