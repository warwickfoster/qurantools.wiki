### File: [app/auth\password_reset.php](https://github.com/andygbannister/qurantools/tree/main/app/auth/password_reset.php 
 
**Purpose**

The code snippet you provided is a PHP script that handles the password reset process for a website. It allows users to reset their passwords by entering a valid reset code.

**Functionality**

- The script checks if the provided reset code exists in the database and has not expired.
- If the code is valid, the script prompts the user to enter a new password.
- The script validates the user's input, ensuring that the new password is at least 8 characters long and matches the confirmation password.
- If the input is valid, the script updates the user's password in the database and displays a success message.
- If the input is invalid, the script displays an error message and prompts the user to try again.

**Key Features**

- Password validation rules
- Expiration check for reset codes
- Error handling and feedback

**Additional Notes**

- The script includes necessary header files and functions.
- The `hash_password()` function is used to securely store the new password in the database.
- The script includes a footer for the website.

**Usage**

- Users can request a password reset by visiting the `/auth/request_password_reset.php` page.
- They will receive an email with a reset code.
- They can then visit the `/password_reset.php` page and enter the reset code along with their new password.

**Purpose**

The purpose of this script is to provide a secure and convenient way for users to reset their passwords.

