# Application Passwords
With Application Passwords you are able to authenticate a user without providing that user’s password directly, instead you will use a base64 encoded string of their username and a new application password.

### CREATING A NEW APPLICATION PASSWORD
1. Make a request on our website, and we will provide you with an application password. Contact us here [APP PASS REQUEST](https://grontoverblik.dk/kontakt/)

2. Use the requested password you recieve from us in your application.

3. Be sure to keep this password somewhere safe, as it will not be given to you again. If you lose this password, it cannot be obtained again. In that case, make a new [APP PASS REQUEST](https://grontoverblik.dk/kontakt/).

## TESTING AN APPLICATION PASSWORD
### WORDPRESS REST API
This test uses the technologies listed below, but you can use any REST API request.

* WordPress REST API
* cURL
* Mac OSX or Linux
* A Mac or Linux terminal
* Local development environment (e.g. MAMP, XAMPP, DesktopServer, Vagrant) running on localhost

1. Now that you have your new password, you will need to base64 encode it using a terminal window as well as your username to use it with the REST API.
The command you will use is as follows:

`shell`
`echo -n "USERNAME:PASSWORD" | base64`

Within this, you will replace USERNAME:PASSWORD with your username and newly generated application password. For example:

`shell`
`echo -n "admin:mypassword123" | base64`

2. Once your username and password are base64 encoded, you are now able to make a simple REST API call using the terminal window to update a post. Because you are performing a POST request, you will need to authorize the request using your newly created base64 encoded access token. If authorized correctly, you will see the post title update to “New Title.”

`shell`
`curl --header "Authorization: Basic ACCESS_TOKEN" -X POST -d "title=New Title" http://LOCALHOST/wp-json/wp/v2/posts/POST_ID}`

When running this command, be sure to replace ACCESS_TOKEN with your newly generated access token, LOCALHOST with the location of your local WordPress installation, and POST_ID with the ID of the post that you want to edit.