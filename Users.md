# Get all: 
**Route:** /users/get_all

**Request:** GET

**Headers:** [Authorization: token]

**Params:** ?limit=1&offset=10

**Results:**

* 200 - Ok:
`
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

        "gender": "female"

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

        "description": "sdsdd"

    }

  ]

}
`