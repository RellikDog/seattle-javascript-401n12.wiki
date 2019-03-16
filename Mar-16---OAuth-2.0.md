What types of grants are there and what are the differences between them?

Web Server Apps - Most common type of application to use oAuth.  Secret can live on server without being exposed

Single Page Apps - Lives on browser after being loaded so secret cannot be securely encoded with this method.  Exchanges the authorization code for a token as the last step without using the secret.   

Mobile Apps - Like a single page app, cannot securely use the client secret because the source code is exposed.

Password - Exchanges username and password for a token directly.  This method should only be used within the same application i.e. to log on to the same account from a different device.   

Application Access - This type of grant should be used when the application needs a token authorization to access an api rather then the user. 