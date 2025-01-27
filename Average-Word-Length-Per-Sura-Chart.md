### File: [app/admin\login_logs.php](https://github.com/andygbannister/qurantools/tree/main/app/admin/login_logs.php)
 
**Purpose**

The provided PHP code snippet is a page that displays a list of user login records along with additional information such as user name, IP address, and administrator status. It also provides options to view the data in chart form.

**Features**

- Displays a table of login records, including date and time, email address, user name, and IP address.
- Differentiates between different user types (administrator and super administrator) with icons.
- Provides links to user details and IP address lookup.
- Offers pagination for browsing through large amounts of data.
- Includes a chart view for visualizing login data.
- Provides a back-to-top button for easy navigation.

**Functionality**

- The code retrieves login records from a database using the `db_return_row()` function.
- It iterates through the results and displays each record in a table row.
- The user name is linked to a user detail page.
- The IP address is linked to a third-party website for IP lookup.
- The page navigator allows users to navigate between different pages of results.
- The chart view is generated using JavaScript and the `chart.js` library.

**Additional Notes**

- The code includes files such as `library/header.php`, `library/footer.php`, and `library/functions.php`.
- The `move_back_to_top_button()` function is used to adjust the position of the back-to-top button when the page navigator is displayed.
- The `$MODE` variable determines whether the page should display in chart or table view.
- The `$FULL_OR_SUMMARY` variable indicates whether the chart should be displayed in full or summary mode.

**Overall, the code provides a comprehensive and visually appealing interface for managing user login data.**

