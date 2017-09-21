# Get: 

**Route:** /users/get/<user_id>

**Request:** GET

**Results:**

* 200 - Ok:


{

        "id": 1,

        "email": "kek",

        "created_at": "2017-08-10T11:00:30.255Z",

        "updated_at": "2017-08-10T11:00:30.255Z",

        "name": "aaa",
 
        "date_of_birth": "2017-08-10T15:44:12.260Z",

        "image_id": 5,

        "user_type": "client",

        "gender": "female",
   
        "address": "Donetsk,
 
        "lat": 48.023704,

        "lng": 37.8069014,

        "distance": 12.1357838875515,

        "bearing": "262.072144537292"

}

404 - Not found

# Get all: 

**Route:** /users/get_all

**Request:** GET

**Params:** ?limit=1&offset=10

**Results:**

* 200 - Ok:

{   

   [

      {

        "id": 1,

        "email": "kek",

        "created_at": "2017-08-10T11:00:30.255Z",

        "updated_at": "2017-08-10T11:00:30.255Z",

        "name": "aaa",
 
        "date_of_birth": "2017-08-10T15:44:12.260Z",

        "image_id": 5,

        "user_type": "client",

        "gender": "female",

        "address": "Donetsk,
 
        "lat": 48.023704,

        "lng": 37.8069014,

        "distance": 12.1357838875515,

        "bearing": "262.072144537292"

      },

      {

        "id": 2,

        "email": "cheburel",

        "created_at": "2017-08-10T15:44:12.260Z",

        "updated_at": "2017-08-10T15:44:12.260Z",

        "name": "sddsds",

        "date_of_birth": "2017-08-10T15:44:12.260Z",

        "image_id": 3,

        "user_type": "professional",

        "gender": "male",

        "background_id": 2,

        "diploma_id": 1,

        "address": "sdsd",

        "phone": "121212",

        "description": "sdsdd",

        "address": "Donetsk,
 
        "lat": 48.023704,

        "lng": 37.8069014,

        "distance": 12.1357838875515,

        "bearing": "262.072144537292"

    }

  ]

}

# Change password: 

**Route:** /users/change_password

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

  "old_password" : "ssddsds",  
  "new_password" : "dsdssdds"

}

**Results:**

* 200 - Ok:

{
        "id": 1,

        "email": "kek",

        "created_at": "2017-08-10T11:00:30.255Z",

        "updated_at": "2017-08-10T11:00:30.255Z",

        "name": "aaa",
 
        "date_of_birth": "2017-08-10T15:44:12.260Z",

        "image_id": 5,

        "user_type": "client",

        "gender": "female"
}

* 403 -Forbidden

# Search for professionals

**Route:** /users/get_professionals

**Request:** GET

**Params:** ?limit=1&offset=10&description=kek&address=addr

**Results:**

* 200 - Ok:

{   

   [

      {

        "id": 2,

        "email": "cheburel",

        "created_at": "2017-08-10T15:44:12.260Z",

        "updated_at": "2017-08-10T15:44:12.260Z",

        "name": "sddsds",

        "date_of_birth": "2017-08-10T15:44:12.260Z",

        "image_id": 3,

        "user_type": "professional",

        "gender": "male",

        "background_id": 2,

        "diploma_id": 1,

        "address": "sdsd",

        "phone": "121212",

        "description": "sdsdd"

    }

  ]

}

* 403 - Unauthorized

# Get me

**Route:** /users/get_me

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   

        "id": 2,

        "email": "cheburel",

        "created_at": "2017-08-10T15:44:12.260Z",

        "updated_at": "2017-08-10T15:44:12.260Z",

        "name": "sddsds",

        "date_of_birth": "2017-08-10T15:44:12.260Z",

        "image_id": 3,

        "user_type": "professional",

        "gender": "male",

        "background_id": 2,

        "diploma_id": 1,

        "phone": "121212",

        "description": "sdsdd",

        "address": "Donetsk,
 
        "lat": 48.023704,

        "lng": 37.8069014,

        "distance": 12.1357838875515,

        "bearing": "262.072144537292"

}

* 403 - Forbidden

# Create:
 
**Route:** /users/create

**Request:** POST

**Body:**

For client users:

{   

   "email": "kek",

   "password": "pass",
    
   "name": "fullname",

   "image": "base64 string of image",

   "date_of_birth" : "2017-08-10",
  
   "gender": "male" or "female" or null,

   "user_type": "client",

   "address" : "addr"
   
}


For professional users:

{   

   "email": "kek",

   "password": "pass",
    
   "name": "fullname",

   "image": "base64 string of image",

   "date_of_birth" : 2131321,
  
   "gender": "male" or "female" or null,

   "user_type": "professional",

   "address": "addr",
   
   "phone": "12228",

   "description": descr",

   "diploma": "base64  of diploma scan",

   "background": "base64  of background"

}


**Results:**

* 200 - Ok:

{   
        "id": 1,

        "email": "kek",

        "created_at": "2017-08-10T11:00:30.255Z",

        "updated_at": "2017-08-10T11:00:30.255Z",

        "name": "aaa",
 
        "date_of_birth": "2017-08-10T15:44:12.260Z",

        "image_id": 5,

        "user_type": "client",

        "gender": "female",

        "address": "Donetsk,
 
        "lat": 48.023704,

        "lng": 37.8069014,

        "distance": 12.1357838875515,

        "bearing": "262.072144537292"

}


# Update:
 
**Route:** /users/update/<id>

**Request:** PUT

**Body:**

For client users:

{   

   "email": "kek",

   "password": "pass",
    
   "name": "fullname",

   "image": "base64 string of image",

   "date_of_birth" : "2017-08-10",
  
   "gender": "male" or "female" or null,

   "address": "addr"
  
}


For professional users:

{   

   "email": "kek",

   "password": "pass",
    
   "name": "fullname",

   "image": "base64 string of image",

   "date_of_birth" : "2017-08-10",
  
   "gender": "male" or "female" or null,

   "address": "addr",
   
   "phone": "12228",

   "description": descr",

   "diploma": "base64  of diploma scan",

   "background": "base64  of background"

}


**Results:**

* 200 - Ok:

{   
        "id": 1,

        "email": "kek",

        "created_at": "2017-08-10T11:00:30.255Z",

        "updated_at": "2017-08-10T11:00:30.255Z",

        "name": "aaa",
 
        "date_of_birth": "2017-08-10T15:44:12.260Z",

        "image_id": 5,

        "user_type": "client",

        "gender": "female",

        "address": "Donetsk,
 
        "lat": 48.023704,

        "lng": 37.8069014,

        "distance": 12.1357838875515,

        "bearing": "262.072144537292"

}

* 403 - Forbidden