Hackatech's API can haddle operations on a user.

# Profile

By hitting this URL, you can get the profile of a user.  
This URL needs a **TOKEN**.

**URL:** `/users/{user_id}`  
**Method:** `GET`  
**Parameters:** None  
**Status:**  
* `200`: The profile has been successfully returned.
* `400`: The token is invalid.
* `403`: You try to access to data of a user on which you dont have permission. 
* `500`: Unknown error !

# Update user profile 

By hitting this URL, you can update the profile of a user.  
This URL needs a **TOKEN**.

**URL:** `/users/{user_id}`  
**Method:** `PUT`  
**Parameters:** 
* `email (Optional)`: The new email of the user.
* `password (Optional)`: The new password of the user.
* `facebook (Optional)`: The facebook account name of the user.
* `twitter (Optional)`: The twitter account name of the user.
* `github (Optional)`: The github account name of the user.

**Status:**  
* `200`: The profile has been successfully update.
* `400`: The token is invalid.
* `403`: You try to update data of a user on which you dont have permission.
* `422`: Parameter(s) missing or invalid.
* `500`: Unknown error !