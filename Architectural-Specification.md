# Architectural Specification
## Overall
We will be using: 
* **Icons:** Material Design Icons
* **Forms & Checkboxes:** Materialize 
* **Chart:** VictoryPi
* **Database:** Firebase
* **Calendar:** Google Calendar API

## Sign-Up
[Description]

**Functionality**

| Names           | Parameters     | Returns  | Behavior |
| ----------------|----------------| ---------| --------------------------|
| validateEmail() | String         | Boolean  | Checks if email is valid  |
| matchPassword() | String, String | Boolean  | Checks if passwords match. If match, returns true, if not, returns false |
| callGoogle()    | String         | Boolean  | Sign into Google account, return true if sign-in was successful, return false if sign in has failed |
| validPassword() | String, String | Boolean  | Checks if password is valid, if valid returns true, if false, returns false  |
| onClickSignUp() |        | Boolean  | Sign up button clicked, push info to Firebase  |
| onClickSignIn() |        | Boolean  | Go to sign in page  |

**Connections**

| Names           | Direction                                                       | Description  | 
| ----------------|-----------------------------------------------------------------| ---------| 
| onClickSignUp() | validateEmail(), matchPassword(), callGoogle(), validPassword() | Checks that all fields are valid before pushing to firebase. If not valid display error message associated with the invalid field (Invalid password, invalid email, passwords don’t match ect) |

## Sign-In
[Description]

**Functionality**

| Names           | Parameters     | Returns  | Behavior |
| ----------------|----------------| ---------| --------------------------|
| onClickSignIn() | Email String, Password String   |  | Sign in button clicked. Verify email and password with firebase. If the password and email combo doesn't work display error message “Invalid email or password” |
| onClickSignUp() |  |  | Checks if passwords match. If match, returns true, if not, returns false |

**Connections**

| Names           | Direction                                                       | Description  | 
| ----------------|-----------------------------------------------------------------| ---------| 
| onClickSignUp() | validateEmail(), matchPassword(), callGoogle(), validPassword() | Checks that all fields are valid before pushing to firebase. If not valid display error message associated with the invalid field (Invalid password, invalid email, passwords don’t match ect) |


