### File: [app/database_error.php](https://github.com/andygbannister/qurantools/tree/main/app/database_error.php)
 
**Purpose**

The provided PHP script is a database error page for a website called Qur&rsquo;an Tools. It displays an error message and provides contact information for the support team.

**Key Features**

- **Title** Database Connection Error
- **Header** Large Qur&rsquo;an Tools logo
- **Message**
    - "Oh dear, this is embarrassing. Something has gone wrong :-(."
    - "Qur&rsquo;an Tools was unable to connect to its databases on the server."
    - "Please contact one of the Qur&rsquo;an Tools team on <?php QT_ADMIN_EMAIL ?> if the error persists."
- **Footer** Website footer

**Technical Details**

- The script includes the necessary configuration file (`library/config.php`) for database connection.
- It uses the `standard_header.php` and `menu_minimum.php` files to render the header and navigation menu.
- The `footer.php` file is included to display the website footer.

**Usage**

This script is typically included in the `index.php` file or any other PHP file where a database connection is required. If an error occurs during the connection process, the script will display the error message and contact information.

**Additional Notes**

- The `QT_ADMIN_EMAIL` constant should be defined in the `config.php` file with the actual email address of the Qur&rsquo;an Tools support team.
- The script assumes that the `library` folder is in the same directory as the `index.php` file.
- The design and layout of the error page can be customized as desired.

