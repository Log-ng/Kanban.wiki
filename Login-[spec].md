# Login

## Screen
|      Site position   |      |
| :-----------: |:-------------:|
|    Screen | [![image](https://www.linkpicture.com/q/login_fix.png)](https://www.linkpicture.com/view.php?img=LPic6331ce0d1bac2823015201)    |
|     Word management      |         | 




## Summary
This is the page when user click login button in website. User need to enter username and password then press Login login to the site.
Besides, user can access to sign up page to register account by clicking on button.


## Item description
* **Item 1:** Username input field

* **Item 2:** Password input field

* **Item 3:** Login button

* **Item 4:** Error notification

* **Item 5:** Sign up button

## Item operations:

* When user access this page:
  * If user has not logged in yet, this page will be shown. If user try to access another page, user will be redirected to Login page.
  * If user has logged in, user will be redirected to Main page.
  * **Item 4** are hidden. If there is an error of username input field or password input filed **Item 4** will be shown.

* User enter username in **Item 1** and password in **Item 2**.

* When user click on **Item 3**, login information will be sent for authentication.
  * If email and password matched, user will be redirected to Main page.
  * If email and password are invalid or mismatched, **Item 4** will be shown with error message and user have to enter the fields again.

* **Item 4** message:
  * When user doesn't enter username: "Username can not be empty!".
  * When user enter wrong password or username: "Username or Password is incorrect!".
  * When user doesn't enter password: "Password can not be empty!".
  * When user doesn't enter both username and password just only show: "Username can not be empty!".
  * If user tries to enter field again, **Item 4** will hidden.

* When user click on **Item 5**, user will be redirected to Sign up Page. 

## Error

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-49ebed94-7fff-50b0-5534-d6d978fe6929"><div dir="ltr" style="margin-left:0.75pt;" align="left">

Error code | Error message | Occur Condition | Note
-- | -- | -- | --
L001 | Username or Password is incorrect ! | When the user input username or password incorrect |  
L002 | Username can not be empty ! | When users don't enter their username. |  
L003 | Password can not be empty ! | When users don't enter their password. |  

</div></b><!--EndFragment-->
</body>
</html>

