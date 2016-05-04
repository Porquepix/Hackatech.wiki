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



# Registration 

# Password reset