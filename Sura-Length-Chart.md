### File: [app/intertextuality\intertextual_browser.php ]https://github.com/andygbannister/qurantools/tree/main/app/intertextuality/intertextual_browser.php 
 
**Purpose**

The provided PHP code snippet implements a page navigation system and data display for an intertextual browser. Let's break down the functionality:

**Data Retrieval and Display**

- The code retrieves intertextual data from a database using a `SELECT` query.
- It iterates through the data and displays it in a table with the following columns:
    - Source name
    - Number of citations
    - Citations
    - Total citations

**Page Navigation**

- The code calculates the total number of pages based on the number of records and items per page.
- It displays a page navigator using the `print_page_navigator()` function.
- Clicking on page numbers or the "Next" and "Previous" buttons updates the URL parameter `START` to navigate between pages.

**Key Features**

- Pagination allows users to view a limited number of records per page.
- The table provides a clear and concise overview of intertextual data.
- The page navigator enables users to easily navigate between pages.

**Additional Notes**

- The code includes JavaScript code to implement tooltips for hover interactions.
- The `move_back_to_top_button()` function may be responsible for positioning a "Back to Top" button.
- The `footer.php` file includes the website footer.

**Overall Functionality**

The intertextual browser provides a user-friendly interface for browsing and exploring intertextual data with paging and navigation capabilities.

