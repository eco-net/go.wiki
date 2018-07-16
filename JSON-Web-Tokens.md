# Setup

Extends the WP REST API using JSON Web Tokens Authentication as an authentication method.
JSON Web Tokens are an open, industry standard RFC 7519 method for representing claims securely between two parties.
Support and Requests please in Github: https://github.com/Tmeister/wp-api-jwt-auth

### USAGE

**/WP-JSON/JWT-AUTH/V1/TOKEN**

This is the entry point for the JWT Authentication.

Validates the user credentials, username and password, and returns a token to use in a future request to the API if the authentication is correct or error if the authentication fails.

**SAMPLE REQUEST USING PHP**

Requirements
* [PHP Guzzle (Curl)](https://github.com/guzzle/guzzle)
* Localhost environment/webserver
* An active account on GO

<pre>
$api = 'https://grontoverblik.dk/wp-json/jwt-auth/v1/token';

    $client = new \GuzzleHttp\Client();

    $response = $client->request('POST', $api, [

        'form_params' => [

            'username' => 'Email',

            'password' => 'Password'],

        'headers' => [

            'Content-type' => 'application/x-www-form-urlencoded; charset=utf-8',

            'Accept' => 'application/json',

            'Content-Length' => 255,

            'User-Agent' => 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/67.0.3396.99 Safari/537.36'
        ],

        'http_errors' => false]);

   $token = $response->getBody()->getContents();
</pre>

**Success response from the server**

<pre>
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9qd3QuZGV2IiwiaWF0IjoxNDM4NTcxMDUwLCJuYmYiOjE0Mzg1NzEwNTAsImV4cCI6MTQzOTE3NTg1MCwiZGF0YSI6eyJ1c2VyIjp7ImlkIjoiMSJ9fX0.YNe6AyWW4B7ZwfFE5wJ0O6qQ8QFcYizimDmBy6hCH_8",
    "user_display_name": "admin",
    "user_email": "admin@localhost.dev",
    "user_nicename": "admin"
}
</pre>

**Error response from the server**

<pre>
{
    "code": "jwt_auth_failed",
    "data": {
        "status": 403
    },
    "message": "Invalid Credentials."
}
</pre>

Once you get the token, you must store it somewhere in your application, ex. in a cookie or using localstorage or etc.
From this point, you should pass this token to every API call

**Sample call using the Authorization header**

<pre>
    $api = 'https://grontoverblik.dk/wp-json/wp/v2/go';

    $token = 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9qd3QuZGV2IiwiaWF0IjoxNDM4NTcxMDUwLCJuYmYiOjE0Mzg1NzEwNTAsImV4cCI6MTQzOTE3NTg1MCwiZGF0YSI6eyJ1c2VyIjp7ImlkIjoiMSJ9fX0.YNe6AyWW4B7ZwfFE5wJ0O6qQ8QFcYizimDmBy6hCH_8'

    $client = new \GuzzleHttp\Client();

    $response = $client->request('POST', $api, [

        'form_params' => [

            'title' => 'Title',

            'content' => 'Content',

            'status': 'publish',

            'meta' => [

            ],
        ],

        'headers' => [

            'Authorization' => "Bearer {$token}"

            'Content-type' => 'application/x-www-form-urlencoded; charset=utf-8',

            'Accept' => 'application/json',

            'Content-Length' => 255,

            'User-Agent' => 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/67.0.3396.99 Safari/537.36'
        ],

        'http_errors' => false]);

    $data = $response->getBody()->getContents();
</pre>

The wp-api-jwt-auth will intercept every call to the server and will look for the Authorization Header, if the Authorization header is present will try to decode the token and will set the user according with the data stored in it.

If the token is valid, the API call flow will continue as always.

### ERRORS
If the token is invalid an error will be returned, here are some samples of errors.

**Invalid Credentials**

<pre>
[
  {
    "code": "jwt_auth_failed",
    "message": "Invalid Credentials.",
    "data": {
      "status": 403
    }
  }
]
</pre>

**Invalid Signature**

<pre>
[
  {
    "code": "jwt_auth_invalid_token",
    "message": "Signature verification failed",
    "data": {
      "status": 403
    }
  }
]
</pre>

**Expired Token**

<pre>
[
  {
    "code": "jwt_auth_invalid_token",
    "message": "Expired token",
    "data": {
      "status": 403
    }
  }
]
</pre>

**/WP-JSON/JWT-AUTH/V1/TOKEN/VALIDATE**

This is a simple helper endpoint to validate a token; you only will need to make a POST request sending the Authorization header.

**Valid Token Response**

<pre>
{
  "code": "jwt_auth_valid_token",
  "data": {
    "status": 200
  }
}
</pre>