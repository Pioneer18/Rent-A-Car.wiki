@Post(login): log user into the application and grant a JWT authentication token
@Post(logout): log user out of the application and expire their JWT authentication token
@Post(change-password): replace user's current password with the new password
@Post(forgot-password): send user a password replacement email
@Post(reset-password): reset the user's password with the password provided by the completed reset password email