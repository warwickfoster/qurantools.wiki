### File: [app/admin\customer_statistics.php](https://github.com/andygbannister/qurantools/tree/main/app/admin/customer_statistics.php)
 
**Purpose**

This page provides a dashboard for administrators to analyze customer activity and statistics.

**Key Features**

* **Period Type** Users can choose to view statistics for the past six months or four weeks.
* **Statistic Type** Users can choose between login statistics and activity statistics.
* **Data Table** A table displays customer statistics based on the selected period and statistic type.
* **JavaScript** The page uses JavaScript to dynamically generate the data table based on the selected options.

**Technical Details**

* **PHP** The page is built using PHP and includes necessary libraries for authentication, configuration, and customer statistics calculations.
* **HTML** The page uses HTML for the overall layout and structure.
* **CSS** The page utilizes CSS for styling and layout purposes.
* **JavaScript** The page relies on JavaScript for data table generation and interaction.

**Functionality**

1. Users select the period type and statistic type from the table controls.
2. The selected options are used to create a `CustomerStatistics` object.
3. The object calculates the customer statistics based on the selected parameters.
4. The JavaScript code converts the statistics data into a data table and displays it on the page.

**Target Audience**

* Administrators

**Benefits**

* Gain insights into customer activity and login trends.
* Identify areas for improvement or customer engagement strategies.
* Monitor customer engagement metrics over time.

**Additional Notes**

* The page requires authentication to access.
* The statistics are calculated based on predefined criteria.
* The page layout and functionality can be further customized as needed.

