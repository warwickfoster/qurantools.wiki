### File: [app/search_hits.php](https://github.com/andygbannister/qurantools/tree/main/app/search_hits.php 
 
**Purpose**

The provided code is a PHP script that generates an HTML page with tables and charts displaying search results related to occurrences of certain words or phrases in the Quran.

**Functionality**

- The script takes search parameters (start of the range, end of the range, and search keywords) as input.
- It connects to a database and retrieves relevant data, including the number of occurrences of each verse and surah in the Quran.
- Based on the search parameters, the script determines whether to display results for verses or surahs.
- It renders HTML tables and charts to visualize the search results, including:
    - A table of verses with their corresponding occurrence counts.
    - A table of surahs with their total occurrence counts.
    - A chart showing the distribution of verses by surah.
- The script includes a legend for the chart and provides additional information about the data.

**Key Features**

- Database connection and data retrieval.
- HTML and CSS output for table and chart presentation.
- Charting functionality using an external library (not included in the code).
- User-friendly interface with table sorting and legend.

**Usage**

- The script can be accessed through a web browser with a valid database connection and PHP configuration.
- The search parameters can be adjusted to filter the results.

**Additional Notes**

- The code requires a database with Quranic data and a charting library (not included).
- The `library/footer.php` file may contain additional code or configuration settings.
- The `charts/provenance_footer.php` file may contain the code for generating the chart.

**Disclaimer**

The provided code is for illustrative purposes only and may require modifications based on the specific database and chart library used.

