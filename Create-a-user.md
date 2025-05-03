# Setting Up User Authentication with REST Client

## Creating a User Account

First, create a new file named `login.rest` in the `backend` folder of your project and add the following code to register a new user:

```
POST http://localhost:3001/api/users
Content-Type: application/json

{
    "name": "Ciro",
    "username": "ciro.iwi",
    "password": "ciro.iwi"
}
```

## Installation and Setup

Install the `REST Client` extension by Huachao Mao in VS Code:

Once installed, open your `login.rest` file and send the request (Click "Send Request").

You should receive a JSON response confirming the user creation with a status code of 201.

## Logging In

After successfully creating the user account, you can now log in to your application using:

* Username: ciro.iwi
* Password: ciro.iwi
