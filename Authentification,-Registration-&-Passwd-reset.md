Hackatech's API can handle users connection and registration as well as password reset. 

# Authentification

By hitting this URL, you can authenticate a user. If the authentification is a success, you will receive a token.  
Use this token in header of the requests which need an authentification. The header need to contain that line: `Authorization: Bearer <token>`.  
To get more information about the token: [JSON Web Token](https://jwt.io/).

**URL:** `/authenticate`  
**Method:** `POST`  
**Parameters:**
* `email`: Email address of the user.
* `password`: Password of the user.
  
**Status:**  
* `200`: The user has been successfully authenticated.
* `401`: The credentials are invalid.
* `422`: Parameter(s) missing or invalid.
* `500`: Unknown error !

# Get the Authenticated User 

By hitting this URL, you can get the user which corresponds to the token.  
This URL needs a **TOKEN**.

**URL:** `/authenticate/user`  
**Method:** `GET`  
**Parameters:** None   
**Status:**  
* `200`: The user has been found.
* `400`: The token is absent.
* `404`: The user has not been found.
* `500`: Unknown error !

# Registration 

By hitting this URL, you can register (create) a user.

**URL:** `/register`  
**Method:** `POST`  
**Parameters:**
* `name`: Name of the user.
* `email`: Email address of the user.
* `password`: Password of the user.   

**Status:**  
* `201`: The user has been successfully registered.
* `422`: Parameter(s) missing or invalid.
* `500`: Unknown error !

# Password reset

## Send a password reset email

By hitting this URL, you can send an email to the user to reset his password.

**URL:** `/password/email`  
**Method:** `POST`  
**Parameters:**
* `email`: Email address of the user.
* `link`: URL of the form to reset the password.  
* `title (Optional)`: Name of the link in the email.  

**Status:**  
* `200`: The email has been successfully send.
* `422`: Parameter(s) missing or invalid.
* `500`: Unknown error !  

## Reset password of a user

By hitting this URL, you can reset password of a user.

**URL:** `/password/reset`  
**Method:** `PUT`  
**Parameters:**
* `email`: Email address of the user.
* `token`: The reset password token (this token is send with the reset password email).  
* `password`: The new password of the user.  

**Status:**  
* `200`: The password has been successfully reset.
* `400`: The token is invalid (it not exists or it not matches with the email).
* `422`: Parameter(s) missing or invalid.
* `500`: Unknown error ! 