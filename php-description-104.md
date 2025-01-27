### File: [app/formulae/formulaic_density_by_sura.php](https://github.com/andygbannister/qurantools/tree/main/app/formulae/formulaic_density_by_sura.php)
 
**Purpose**

The provided code is a PHP script that generates a report on the formulaic density of verses in the Quran.

**Functionality**

* The script connects to a database and retrieves data about the formulaic density of each verse in the Quran.
* The data is grouped by the provenance (Meccan or Median) of the suras.
* The script displays a table showing the total number of verses, the total number of verses that are part of a formula, and the overall formulaic density for each sura.
* The script also displays a chart for each sura that shows the distribution of formulaic density across the verses.

**Data Retrieval**

* The script uses SQL queries to retrieve the following data:
    * Total number of verses in each sura
    * Total number of verses that are part of a formula
    * Formulaic density for each verse
* The data is stored in variables for later use.

**Table Display**

* The script creates a HTML table that displays the following information:
    * Sura name
    * Total number of verses
    * Total number of verses that are part of a formula
    * Overall formulaic density
    * Average formulaic density
* The table is styled using CSS.

**Chart Display**

* The script uses the `Tipped` JavaScript library to display charts for each sura.
* The charts show the distribution of formulaic density across the verses.

**Footer**

* The script includes a footer that contains copyright information.

**Usage**

To use the script, simply run it on a web server. The report will be displayed in a web browser.

**Additional Features**

* The script can be modified to display formulaic density for different verse lengths (not just verses of length 3).
* The script can be extended to include additional data, such as the number of words in each verse.

