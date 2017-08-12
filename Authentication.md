# Login:
 
**Route:** /auth/login

**Request:** PUT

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


# Logout:
 
**Route:** /auth/logout

**Request:** PUT

**Headers:** [Authorization: token]

**Results**

* 204 - OK


