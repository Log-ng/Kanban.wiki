# Sign up

## Screen
|      Site position   |      |
| :-----------: |:-------------:|
|    Screen | <img width="647" alt="signuppage" src="https://user-images.githubusercontent.com/86917900/193080513-9662a73d-5dee-4618-86cc-9bc741b072af.png">    |
|     Word management      |         | 


## Summary

This page will be displayed when the user clicks the “Sign up” button on the Login page or the Home page. Users need to enter their username, password, fullname and confirm password then press "Next" button. Users can go to the Login page by clicking the "Log in" text.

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

- The user will type text to **Item 1** to enter username information. The username must be in 4 - 30 characters. If the user is longer than 30 characters or less 4 characters error message will be shown (after click **Item 6**).

- The user will type text to **Item 2** to enter fullname information. The fullname must be in 4 - 30 characters. If the user is longer than 30 characters or less 4 characters error message will be shown (after click **Item 6**).

- The user will type text to **Item 3** to enter password information. The password must be in 2 - 20 characters. If the user is longer than 20 characters or less 2 characters error message will be shown (after click **Item 6**).

- The user will type text to **Item 4** to enter confirm password information. The confirmed password must be matched with the password, if not an error message will be shown (after click **Item 6**).

- If one of the errors below occurred and after click **Item 6**, **Item 5** will show list errors occurred and the line under each field change to red color. When user tries to input field again, **Item 5** will be hidden.

- When **Item 6** is clicked: 
    - Register information will be sent to the server.
    - If there is no text in 1 of 4 fields in the sign up form, the registered information will not be submitted.
    - If the username already exists or the password is not matched with the confirmed password, the registered information will be not submitted.
    - If the username or email hasn't existed and the password matches the confirmed password, the user will be redirected to the login page.

- When **Item 7** is clicked, the user will be redirected to the Login page.

## Error

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-49ebed94-7fff-50b0-5534-d6d978fe6929"><div dir="ltr" style="margin-left:0.75pt;" align="left">

Error code | Error message | Occur Condition 
-- | -- | -- 
S001 | Username must be in 4 - 30 characters and only letters and numbers are allowed. | When the user input username longer than 30 characters or less 4 characters or contains special characters, Space.|  
S002 | Fullname must be in 4 - 30 characters and only letters allowed. | When the user input fullname longer than 30 characters or less 4 characters or contains special characters, number. |  
S003 | Password must be in 2 - 20 characters and at least one special character. | When the user input password longer than 20 characters or less 2 characters or don't have any special characters |  
S004 | Password did not match confirmation ! | When the user input two fields password, confirm password unmatched !|  
S005 | Username already exists ! | When the user input username exist. |  
</div></b><!--EndFragment-->
</body>
</html>