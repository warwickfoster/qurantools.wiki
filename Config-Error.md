### File: [app/charts\chart_formulaic_diversity_per_sura.php](https://github.com/andygbannister/qurantools/tree/main/app/charts/chart_formulaic_diversity_per_sura.php 
 
**Purpose**

The provided code snippet is a PHP script that generates a chart displaying the formulaic diversity of surahs in the Quran.

**Key Features**

- Allows users to filter Suras by provenance (Meccan, Median, or All).
- Provides options to sort the results by Sura number or the number of different formulae used.
- Visualizes the data using a chart library called Chart.js.

**Script Structure**

The script consists of multiple sections:

- **Header** Includes necessary HTML and PHP code.
- **Content**
    - Displays filters for provenance, count, and sorting.
    - Creates a chart container element.
- **Footer** Includes provenance and print control information.

**Code Explanation**

- **Variables**
    - `$FORMULA_LENGTH`: Represents the formula length.
    - `$FORMULA_TYPE`: Represents the formula type.
    - `$PROV`: Represents the provenance filter.
    - `$per100words`: Represents the count filter.
    - `$sort`: Represents the sorting option.

- **Chart Data**
    - The script retrieves data for the chart from an external source (not included in the provided code).

- **Chart Options**
    - Configures the chart type, data, labels, and styling options.

**Usage**

- The script can be accessed at a specific URL with query parameters to set the filter options.
- The chart will be dynamically generated based on the selected parameters.

**Benefits**

- Provides a visual representation of formulaic diversity in the Quran.
- Enables users to explore different filter options to gain insights into the distribution of formulae.
- Supports interactive chart interactions, such as hover and click events.

**Additional Notes**

- The code requires the Chart.js library and PHP dependencies.
- The data source for the chart is not included in the provided code snippet.
- The script can be customized to include additional features and functionalities.

