# Sign up

## Screen
|      Site position   |      |
| :-----------: |:-------------:|
|    Screen | <img width="647" alt="signuppage" src="https://user-images.githubusercontent.com/86917900/193080513-9662a73d-5dee-4618-86cc-9bc741b072af.png">    |
|     Word management      |         | 


## Summary
This page will be displayed when the user clicks the “Sign up” button on the Login page or the Home page. Users need to enter their username, password, fullname and confirm password then press "Next" button. Users can go to the Login page by clicking the "Login" text.
## Item descriptions
* **Item 1:** Username input field.
* **Item 2:** Fullname input field.
* **Item 3:** Password input field.
* **Item 4:** Confirm password field.
* **Item 5:** Error message.
* **Item 6:** "Next" button to confirm sign up an account.
* **Item 7:** The link redirects to the Login page.
## Operations
- When users access this page, if the user successfully registered, the user will be redirected to the Login page.
- The user will type text to Item-1 to enter username information. The username must be less than 20 characters. If the user is longer than 20 characters an error message will be shown.
- The user will type text to Item-3 to enter email information. The email must be in the correct format. If not an error message will be shown.
- The user will type text to Item-4 to enter password information. The password must be at least 8 characters, one uppercase letter, one lowercase letter, and a special character.
- The user will type text to Item-5 to enter confirm password information. The confirmed password must be matched with the password, if not an error message will be shown.
- When Item-6 is clicked: 
    - Register information will be sent to the server.
    - If there is no text in 1 of 4 fields in the sign-up form, the registered information will not be submitted.
    - If the username or email already exists or the password is not matched with the confirmed password, the registered information will be not submitted.
    - If the username or email hasn't existed and the password matches the confirmed password, the user will be redirected to the login page.
- When Item-7 is clicked, the user will be redirected to the login page.
- After creating new account, an "Uncategorized" Category will be added for this user.
## Internal specification
### Schema, Data
* Users

CREATE TABLE `users`(\
    &emsp; `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,\
    &emsp;`username` VARCHAR(255) NOT NULL,\
    &emsp;`password` VARCHAR(255) NOT NULL,\
    &emsp;`first name VARCHAR(255) NULL,\
    &emsp;`lastname` VARCHAR(255) NULL,\
    &emsp;`avatar` VARCHAR(255) NULL,\
    &emsp;`email` VARCHAR(255) NULL,\
);
### Operation on this table
* Insert: when the user registered an account successfully

## API
- *POST: API/sign-up*

    The API is used when the user clicks the Create account button.

    Params:
    | params    | type   | require |
    | ---       | ---    | ---     |
    | username  | string | true    |
    | email  | string | true    |
    | password  | string | true    | 
    | confirm_password  | string | false    |

    Response:

    - Success

        ```JSON
        {
             "user": {
                 "username": "username_string",
                 "email": "email_string",
                 "id": user_id
             },
             "token": "token_string"
        }
        ```

    - Failure
        - Case 1: The username field is empty

            ```JSON
            {
                "message": "The username field is required.",
                "errors": {
                       "username": [
                            "The username field is required."
                     ]
                 }
            }
            ```
        - Case 2: The email field is empty

            ```JSON
            {
                "message": "The email field is required.",
                "errors": {
                       "email": [
                            "The email field is required."
                     ]
                 }
            }
            ```

        - Case 3: Password field is empty

            ```JSON
            {
                "message": "The password field is required.",
                "errors": {
                       "password": [
                            "The password field is required."
                     ]
                 }
            }
            ```

        - Case 4: Password confirmation does not match

            ```JSON
            {
                "message": "The password confirmation does not match.",
                "errors": {
                       "password": [
                            "The password confirmation does not match."
                     ]
                 }
            }
            ```

        - Case 5: Invalid email

            ```json
            {
                "message": "The email must be a valid email address.",
                "errors": {
                       "email": [
                            "The email must be a valid email address."
                     ]
                 }
            }
            ```

