# Login:
 
**Route:** /auth/login

**Request:** POST

**Body:**

{

     "email" : "email",
     
     "password" : "password"

}

**Results**

* 200 - OK

{

  "token" : "token"

}

401 - Unauthorized

# Login Twitter:
 
**Route:** /auth/login_twitter

**Request:** POST

**Body:**

{

     "access_token": "daadasasdas",

      "access_token_secret": "saffsdjkfds"

}

# Login Google:
 
**Route:** /auth/login_google

**Request:** POST

**Body:**

{

     "authorization_code": "daadasasdas",

}

**Results**

* 200 - OK

{

  "token" : "token"

}

401 - Unauthorized

# Logout:
 
**Route:** /auth/logout

**Request:** POST

**Headers:** [Authorization: token]

**Results**

* 204 - OK


