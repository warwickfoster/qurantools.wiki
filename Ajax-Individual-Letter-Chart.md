### File: [app/config_error.php ]https://github.com/andygbannister/qurantools/tree/main/app/config_error.php 
 
**Description**

The provided PHP code is the structure of a custom 404 error page for a Qur&rsquo;an Tools website.

- To provide a professional and informative error message to users when they encounter a 404 error.
- To allow users to contact the Qur&rsquo;an Tools team for assistance.

**Key Features**

- Uses a session for user authentication and regeneration.
- Requires configuration files and functions.
- Includes a standard header, footer, and menubar.
- Displays a large QT logo, error message, and contact information.

**Functionality**

- When a user attempts to access a non-existent page, the server returns a 404 error.
- The PHP code receives this error and includes the custom 404 page.
- The page displays a message indicating that something has gone wrong and provides contact information for the Qur&rsquo;an Tools team.

**Technical Details**

- PHP language
- HTML and CSS for the error page
- Session management for user authentication

**Additional Notes**

- The `QT_ADMIN_EMAIL` constant should be defined in the `config.php` file with the actual email address of the Qur&rsquo;an Tools team.
- The `menu.php` and `footer.php` files should contain the necessary code for the menubar and footer of the website.

