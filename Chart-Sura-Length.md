### File: [app/auth/login.php](https://github.com/andygbannister/qurantools/tree/main/app/auth/login.php)
 
**Purpose**

The code snippet you provided is the PHP script for a login page in a Qur'an Tools application. It handles user authentication and provides various functionalities based on the session variables set in the `/auth/auth.php` file.

**Key Features**

- Wipes all session variables before displaying the login form.
- Checks for session variables indicating password reset, account lock, and consumer errors.
- Provides a login form with email address and password fields.
- Offers a password reset link and a message for users without an account.
- Includes branding text based on the application configuration.
- Provides a link to go back if the account is locked.

**Functionality**

- The script first includes necessary PHP files and sets variables from the session.
- It then displays a welcome message and the login form.
- If the password has been reset, a message prompts users to send a password reset code.
- If the account is locked, an error message is displayed with a link to go back.
- The login form submits to the `$redirect_link` specified in the session or the `/home.php` page if not set.
- The script includes JavaScript for login functionality and branding text.

**Target Audience**

- Users trying to log in to the Qur'an Tools application.
- Users who have forgotten their password or need to reset it.

**Benefits**

- Secure login process with password hashing.
- User-friendly interface with clear messages.
- Brand customization through configuration.

**Additional Notes**

- The `AUTH_REDIRECT_LINK` constant is used to store the redirect destination after successful login.
- The `is_user_registration_allowed()` function is assumed to be available in the `library/functions.php` file.
- The `branding_text()` function is assumed to be available in the `library/functions.php` file.

