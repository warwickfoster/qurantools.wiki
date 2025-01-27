### File: [app/library/standard_header.php](https://github.com/andygbannister/qurantools/tree/main/app/library/standard_header.php)
 
**Purpose**

The code snippet you provided defines the HTML elements that should be included in the `<head>` section of most pages on a website.

**Key Points**

* **Meta Tags**
    * Charset declaration
    * Robots meta tag (disallowing search engines from indexing and following the page)
    * X-UA-Compatible meta tag for better browser rendering
    * Viewport meta tag for responsive design
* **Stylesheets**
    * Linked stylesheet with the path specified by `$asset_paths['qt_styles_path']`
* **Favicon**
    * Linked favicon image with the path "/images/logos/logo-favicon.png"
* **JavaScript**
    * Linked JavaScript file with the path specified by `$asset_paths['qt_javascript_path']`
* **Maintenance Mode**
    * Checks if maintenance mode is enabled and redirects to the `maintenance.php` page if necessary, unless the user is an administrator or the `IGNORE_MAINTENANCE_MODE` GET parameter is set.

**Additional Notes**

* The code requires the `auth/auth_functions.php` and `functions.php` files to be included.
* The `$logged_in_user` variable is set based on the `auth.php` file.
* The `$asset_paths` variable is set using the `get_asset_paths()` function.
* The code includes jQuery on every page, which might affect performance for pages that don't need it.
* The code includes code to record the page rendering time for administrators.

**Purpose**

The code sets up the basic HTML structure and includes essential resources required for most pages of the website. It handles tasks such as setting the character encoding, disabling search engine indexing, and implementing maintenance mode.

