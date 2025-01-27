### File: [app/ajax\ajax_buckwalter_list.php ]https://github.com/andygbannister/qurantools/tree/main/app/ajax/ajax_buckwalter_list.php 
 
**Purpose**

The PHP script you provided powers the Extra Characters List Pop Up on the home page. It displays a table containing Arabic glyphs, their Buckwalter Encoding (a phonetic representation of Arabic letters), and descriptions.

**Functionality**

- The script connects to the database and retrieves data from the `BUCKWALTER-ENCODING` table.
- It iterates over the table rows, each representing an Arabic character.
- For each character, it displays the glyph, Buckwalter Encoding, and description in a table row.
- Clicking on any of these elements triggers the `AddText()` function, which inserts the corresponding character into a textarea or other input field.

**Key Features**

- **Arabic Glyphs** Displays a list of Arabic letters in their Unicode format.
- **Buckwalter Encoding** Provides a phonetic representation of the Arabic letters, simplifying their use in text input fields.
- **Descriptions** Offers additional context and information about each character.
- **Clickable Elements** Each element in the table row is clickable, triggering the `AddText()` function when clicked.

**Target Audience**

This script is intended for users who need to enter Arabic text in a form or input field. It can be particularly helpful for non-Arabic speakers who are unfamiliar with the Buckwalter Encoding system.

**Usage**

The script should be included in a web page where it is desired to display the Extra Characters List Pop Up. It should be placed within `<html>` and `<body>` tags, and the necessary CSS and JavaScript files should be linked.

**Additional Notes**

- The `library/functions.php` file is assumed to contain functions for database connection and data retrieval.
- The `style` attribute in the HTML code may need to be adjusted to position the table elements properly.
- The `AddText()` function is not included in the script but should be defined elsewhere to handle the insertion of text into the input field.

