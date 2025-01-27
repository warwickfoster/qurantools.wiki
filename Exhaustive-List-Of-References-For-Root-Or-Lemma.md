### File: [app/charts/chart_verbs.php](https://github.com/andygbannister/qurantools/tree/main/app/charts/chart_verbs.php)
 
**Purpose**

The provided code snippet is a PHP script that generates a bar chart using the FusionCharts JavaScript library to display the occurrences of a specific verb in the Quran.

**Key Features**

- **Data Retrieval** The script retrieves data about verb occurrences, including the surah, verse, and count of occurrences, from a database or other data source.
- **Chart Creation** Using FusionCharts JavaScript library, the script creates a bar chart with surah names on the x-axis and the count of verb occurrences on the y-axis.
- **Chart Customization** The chart can be customized with labels, titles, and other styling options.
- **Interactive Features** The chart includes interactive features such as hover events to display additional information about each bar.

**Usage**

The script can be used to visualize the distribution of verb occurrences in the Quran, allowing users to explore which suras contain the most or least occurrences of a specific verb.

**Code Breakdown**

- **Data Retrieval** The script retrieves data about verb occurrences from a database or other data source using SQL queries or other data retrieval methods.
- **Chart Initialization** The script initializes a new FusionCharts object and sets the chart type, data source, and other chart options.
- **Chart Rendering** The script renders the chart in an HTML element with the ID `chartContainer`.
- **Chart Interaction** The script attaches event listeners to the chart to handle user interactions such as hover events.

**Additional Features**

- **Provenance Control** The script allows users to filter the results by surah provenance (Meccan, Medinan, or all suras).
- **Count Options** The script provides options to count occurrences based on all occurrences or occurrences per 100 words.
- **Sorting** The script allows users to sort the results by surah number or verb occurrences.

**Conclusion**

The provided PHP script is a comprehensive solution for visualizing verb occurrences in the Quran. It offers interactive features, customization options, and data filtering capabilities, making it a valuable tool for Quranic analysis and research.

