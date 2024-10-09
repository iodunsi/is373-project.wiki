* **Initiative:** Create a secure and easy to use user authentication system

* **Epic 1:** Create a working registration page with proper with validation, safety, and user feedback

  * **Story:** As an user to create an account I would need to be able to type in my email, username, password, and confirm the password 

  * **Story:** As I am typing my email I want to know if I am following the proper email format or not so I know if I made a simple typo or not

  * **Story:** While I am typing the password there should be safety precautions that hide the input behind dots so no one behind me can see my password
 
  * **Story:** When typing the password I should be told the requirements so I know exactly what to include

  * **Story:** Upon typing the confirm password, I should be told if the passwords match or not so I know if there was a typo or error

  * **Story:** After filling out the forum I want instant feedback without erasing all my data if there’s a problem so I don’t have to retype all my information

  * **Story:** As a user upon submission I want to know if I was already registered or not, if my email or username is already registered 

  * **Story:** Upon submission I want to be redirected to the actual website which states I’m successfully registered so I know it was successful

* **Epic 2:** Create a working login page

  * **Story:** As an user I would want to log in via entering my email or username and password so I don’t have to type both my email and username
 
  * **Story:** Upon submission, if there’s an error I want to receive feedback stating the username/email or password is invalid so I know something I typed was wrong

  * **Story:** If successful, I want to be redirected with a message saying logged in or welcome so I know it was actually successful 

  * **Story:** If I have a 2FA I want to receive a message with adequate time to check my phone/email and then type it 
 
  * **Story:** As an user if I forgot my password, I would want to press forgot password to email me a password reset link



**Acceptance Criteria**

* There should be a username and password validation and verification system in place. 
* Usernames must be unique, passwords must meet specific criteria (numbers, special characters, capital letters, etc.)
* Login page should allow users to login with their respective email or username and password.
* If login fails, an error message indicating what the issue is should be displayed. (ex. Invalid email, username or password)
* After a successful login, users should be met with a confirmation message (ex. “Welcome back”)
* Feedback should be very clear about whether or not a username is already registered.
* There should be a verification and validation system in place for email. (ex. [soandso@email.com](mailto:soandso@email.com)) 
* The system should check if email is already registered. 
* Feedback should tell the user if the email is inputted incorrectly, or already in use.
* Validation should be simultaneous with typing, as soon as a user misses a @ in an email format, they should be alerted. Similarly, if a user is typing a password that is too short in length, an on screen message should tell them that “Password must be at least 8 characters” or something similar. 
* After submission, feedback should be clearly displayed without wiping the form data clean.
* After successful registration, the user must be met with a page with a confirmation message (ex. “Registration successful!”)
* If 2FA is enabled users must receive a code with their preferred method, and have time to input the code to authenticate their login.
* A “Forgot Password” link should automatically trigger an email with a password email link to the email address on file.



