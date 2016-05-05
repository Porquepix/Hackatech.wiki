Hackatech's API can handle users connection and registration as well as password reset. 

# Authentification

By hitting this URL, you can authenticate a user. If the authentification is a success, you will receive a token.  
Use this token in header of the requests which need an authentification. The header need to contain that line: `Authorization: Bearer <token>`.  
To get more information about the token: [JSON Web Token](https://jwt.io/).

**URL:** `/authenticate`  
**Method:** `POST`  
**Parameters:**
* `email`: Email address of the user you want authentificate.
* `password`: Password of the user you want authentificate.
  
**Status:**  
* `200`: The user has been successfully authenticated.
* `401`: The credentials are invalid.
* `422`: Email address or password missing. Or email address not valid.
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
* `name`: Name of the user you want create.
* `email`: Email address of the user you want create.
* `password`: Password of the user you want create.   

**Status:**  
* `201`: The user has been successfully registered.
* `422`: Name, email address or password missing. Or email address not valid. Or username / email address already used.
* `500`: Unknown error !

# Password reset