# Get my bookings: 

**Route:** /bookings/get_my_bookings

**Params:** ?limit=1&offset=10

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   

   [

      {

        "id": 5,

        "activity_id": 12,

        "date": "0022-01-01T00:00:00.000Z",

        "num_of_participants": 2,

        "is_validated": false,

        "created_at": "2017-08-16T16:48:56.921Z",

        "updated_at": "2017-08-16T16:48:56.921Z",

        "user_id": 29

       },

  ]

}

* 403 - Forbidden

# Get my past bookings: 

**Route:** /bookings/get_past_bookings

**Params:** ?limit=1&offset=10

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   

   [

      {

        "id": 5,

        "activity_id": 12,

        "date": "0022-01-01T00:00:00.000Z",

        "num_of_participants": 2,

        "is_validated": false,

        "created_at": "2017-08-16T16:48:56.921Z",

        "updated_at": "2017-08-16T16:48:56.921Z",

        "user_id": 29

       },

  ]

}

* 403 - Forbidden

# Get my future bookings: 

**Route:** /bookings/get_future_bookings

**Params:** ?limit=1&offset=10

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   

   [

      {

        "id": 5,

        "activity_id": 12,

        "date": "0022-01-01T00:00:00.000Z",

        "num_of_participants": 2,

        "is_validated": false,

        "created_at": "2017-08-16T16:48:56.921Z",

        "updated_at": "2017-08-16T16:48:56.921Z",

        "user_id": 29

       },

  ]

}

* 403 - Forbidden

# Get activity bookings: 

**Route:** /bookings/get_activity_bookings/<activity_id>

**Params:** ?limit=1&offset=10

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   

   [

      {

        "id": 5,

        "activity_id": 12,

        "date": "0022-01-01T00:00:00.000Z",

        "num_of_participants": 2,

        "is_validated": false,

        "created_at": "2017-08-16T16:48:56.921Z",

        "updated_at": "2017-08-16T16:48:56.921Z",

        "user_id": 29

       },

  ]

}

* 403 - Unauthorized


# Create:
 
**Route:** /bookings/create

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

        "activity_id": 1,

        "num_of_participants" : 2,

        "date" : "year-MM-ddThh:mm:ss"
}

**Results:**

* 200 - Ok:

{   
        
        "id": 5,

        "activity_id": 12,

        "date": "0022-01-01T00:00:00.000Z",

        "num_of_participants": 2,

        "is_validated": false,

        "created_at": "2017-08-16T16:48:56.921Z",

        "updated_at": "2017-08-16T16:48:56.921Z",

        "user_id": 29

}

* 403 - Forbidden

* 422 - error in fields, or max number of bookings per day reached

# Validate booking:
 
**Route:** /bookings/validate_booking

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

         "booking_id" : 2

}

**Results:**

* 200 - Ok:

{   
         
         "id": 5,

        "activity_id": 12,

        "date": "0022-01-01T00:00:00.000Z",

        "num_of_participants": 2,

        "is_validated": false,

        "created_at": "2017-08-16T16:48:56.921Z",

        "updated_at": "2017-08-16T16:48:56.921Z",

        "user_id": 29

}

* 403 - Forbidden

* 404 - not found

# Update:
 
**Route:** /bookings/update/<booking_id>

**Headers:** [Authorization: token]

**Request:** PUT

**Body:**

{

         "num_of_participants" : 2,

        "date" : 12122

}

**Results:**

* 200 - Ok:

{   
         
         "id": 5,

        "activity_id": 12,

        "date": "0022-01-01T00:00:00.000Z",

        "num_of_participants": 2,

        "is_validated": false,

        "created_at": "2017-08-16T16:48:56.921Z",

        "updated_at": "2017-08-16T16:48:56.921Z",

        "user_id": 29

}

* 403 - Forbidden

* 404 - not found

* 422 - error in fields, or max number of bookings per day reached


# Delete:
 
**Route:** /bookings/delete/<booking_id>

**Request:** DELETE

**Headers:** [Authorization: token]

**Results**

* 204 - OK
* 403 - Forbidden
* 404 - Not found