### File: [app/admin\failed_searches.php ]https://github.com/andygbannister/qurantools/tree/main/app/admin/failed_searches.php 
 
**Purpose**

The provided PHP code is a PHP script that displays a list of failed search records along with various user information.

**Functionality**

- Retrieves failed search records from a database based on specified filters.
- Displays the list of records in a tabular format with columns for record number, search term, user name, timestamp, and an option to delete individual records.
- Provides pagination for navigating through multiple pages of results.
- Displays a chart container that can be used to render a chart based on the data.
- Includes a footer with the site's copyright information.

**Key Features**

- User authentication and authorization to restrict access to certain features based on user privileges.
- Data filtering options to allow users to search for specific records.
- Pagination for improved user experience.
- Chart visualization to provide insights into search data.

**Code Structure**

- The code is structured into functions for displaying the header, footer, page navigator, and the list of failed search records.
- The `db_return_row()` and `db_rowcount()` functions are used to interact with the database.
- The `print_page_navigator()` function is used to generate the pagination links.

**Technical Details**

- PHP language
- MySQL database
- HTML, CSS, JavaScript

**Usage**

- The script can be used by website administrators to monitor and manage failed search requests.
- It provides insights into user behavior and can be used to optimize search functionality.

**Additional Notes**

- The code assumes that the necessary database connection and user authentication are established.
- The specific chart visualization used can be customized based on the requirements.
- The script can be modified to suit the specific needs of the website.

