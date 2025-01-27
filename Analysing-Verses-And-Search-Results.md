### File: [app/verse_browser.php](https://github.com/andygbannister/qurantools/tree/main/app/verse_browser.php 
 
**Purpose**

The verse browser displays the results of a search query, allowing users to navigate and view individual verses.

**Features**

- Displays verses with transliteration, translation, and Arabic script.
- Provides navigation features for paging through results.
- Offers options to copy verse references or entire lists of verses.
- Includes a tooltip mechanism for displaying additional information.

**Functionality**

1. **Search Query** The user submits a search query, which is processed and results in a list of verses.
2. **Result Display** The verses are displayed in a table format with the following columns:
    - Surah number and name
    - Verse number
    - Transliteration
    - Translation
    - Arabic script
3. **Navigation** The page navigator allows users to navigate between pages of results.
4. **Copy Functionality** Users can click a button to copy individual verse references or an entire list of verses to their clipboard.
5. **Tooltip** Hovering over certain elements triggers tooltips with additional information, such as word definitions or contextual notes.

**Technical Details**

- The page uses PHP, HTML, CSS, and JavaScript.
- The verse data is retrieved from a database.
- The tooltip functionality is implemented using the Tipped library.
- The navigation features are implemented using the Bootstrap pagination component.

**Usage**

The verse browser can be used by anyone interested in studying the Quran, including students, scholars, and readers. It provides a convenient and informative tool for exploring the verses of the Quran.

**Additional Notes**

- The verse browser can be customized with different translation options and search filters.
- The user interface can be enhanced with additional features, such as word search functionality.

