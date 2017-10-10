# Get all: 

**Route:** /activities/get_all

**Request:** GET

**Params:** ?limit=1&offset=10&title=title&description=descr&address=adddr&user_id=1&dates[]=2015-10-03T00:32&dates[]=2015-10-03&category[]=cat&sub_category[]=sub_cat

**Results:**

detailed_address, lat, lng showed only for users who booked in

* 200 - Ok:

{   

   [

      {

        "id": 8,

        "image_id": 33,

        "title": "ff",

        "price": 222,

        "num_of_bookings": 22,

        "address": "sd",

        "detailed_address": "donetsk",

        "description": "dsds",

        "category": "cat",

        "sub_category": "subcat",

        "created_at": "2017-08-11T15:19:33.747Z",

        "updated_at": "2017-08-11T15:19:33.747Z",

        "user_id": 22,

        "calendar": [],

        "rate": 4.8,

        "lat": 48.023704,

        "lng": 37.8069014,

        "distance": 7.54082650006228,

        "bearing": "262.072144537292"
    },
    {

        "id": 10,

        "image_id": null,

        "title": null,

        "price": null,

        "num_of_bookings": null,

        "address": null,

        "description": null,

        "category": "cat",

        "sub_category": "subcat",

        "created_at": "2017-08-12T12:34:15.921Z",

        "updated_at": "2017-08-12T12:34:15.921Z",

        "user_id": 21,

        "calendar": [

            {

                "id": 23,

                "date": "0022-01-01T00:00:00.000Z",

                "activity_id": 10,

                "created_at": "2017-08-12T12:34:15.935Z",

                "updated_at": "2017-08-12T12:34:15.935Z"

            },

            {

                "id": 24,

                "date": "0222-01-01T00:00:00.000Z",

                "activity_id": 10,

                "created_at": "2017-08-12T12:34:15.941Z",

                "updated_at": "2017-08-12T12:34:15.941Z"

            }

        ],

        "rate": 4.8

    }

  ]

}

* 403 - Forbidden

# GET

**Route:** /activities/get/<activity_id>

**Request:** GET

**Results:**

* 200 - Ok:

detailed_address, lat, lng showed only for users who booked in

 {

        "id": 8,

        "image_id": 33,

        "title": "ff",

        "price": 222,

        "num_of_bookings": 22,

        "address": "sd",

        "description": "dsds",

        "category": "cat",

        "sub_category": "subcat",

        "created_at": "2017-08-11T15:19:33.747Z",

        "updated_at": "2017-08-11T15:19:33.747Z",

        "user_id": 22,

        "calendar": [],

        "rate": 4.8,

        "detailed_address": "detailed_address",

        "lat": 48.023704,

        "lng": 37.8069014,

        "distance": 7.54082650006228,

        "bearing": "262.072144537292"
}

* 403 - Unauthorized

# Get free slots:
 
**Route:** /activities/get_free_slots/<activity_id>

**Params:** ?date=2017-01-29

**Request:** GET

**Result**

200 - Ok

{

    "free_slots": 5

}


# Discover: 

**Route:** /activities/discover

**Request:** GET

**Params:** ?limit=1&offset=10&title=title&description=descr&address=adddr&user_id=1&dates[]=2015-10-03T00:32&dates[]=2015-10-03&radius=15

radius in kilometers

**Results:**

detailed_address, lat, lng showed only for users who booked in

* 200 - Ok:

{   

   [

      {

        "id": 8,

        "image_id": 33,

        "title": "ff",

        "price": 222,

        "num_of_bookings": 22,

        "address": "sd",

        "detailed_address": "donetsk",

        "description": "dsds",

        "category": "cat",

        "sub_category": "subcat",

        "created_at": "2017-08-11T15:19:33.747Z",

        "updated_at": "2017-08-11T15:19:33.747Z",

        "user_id": 22,

        "calendar": [],

        "rate": 4.8,

        "lat": 48.023704,

        "lng": 37.8069014,

        "distance": 7.54082650006228,

        "bearing": "262.072144537292"
    },
    {

        "id": 10,

        "image_id": null,

        "title": null,

        "price": null,

        "num_of_bookings": null,

        "address": null,

        "description": null,

        "created_at": "2017-08-12T12:34:15.921Z",

        "updated_at": "2017-08-12T12:34:15.921Z",

        "user_id": 21,

        "calendar": [

            {

                "id": 23,

                "date": "0022-01-01T00:00:00.000Z",

                "activity_id": 10,

                "created_at": "2017-08-12T12:34:15.935Z",

                "updated_at": "2017-08-12T12:34:15.935Z"

            },

            {

                "id": 24,

                "date": "0222-01-01T00:00:00.000Z",

                "activity_id": 10,

                "created_at": "2017-08-12T12:34:15.941Z",

                "updated_at": "2017-08-12T12:34:15.941Z"

            }

        ],

        "rate": 4.8

    }

  ]

}

* 403 - Forbidden


# GET

**Route:** /activities/get/<activity_id>

**Request:** GET

**Results:**

* 200 - Ok:

detailed_address, lat, lng showed only for users who booked in

 {

        "id": 8,

        "image_id": 33,

        "title": "ff",

        "price": 222,

        "num_of_bookings": 22,

        "address": "sd",

        "description": "dsds",

        "category": "cat",

        "sub_category": "subcat",

        "created_at": "2017-08-11T15:19:33.747Z",

        "updated_at": "2017-08-11T15:19:33.747Z",

        "user_id": 22,

        "calendar": [],

        "rate": 4.8,

        "detailed_address": "detailed_address",

        "lat": 48.023704,

        "lng": 37.8069014,

        "distance": 7.54082650006228,

        "bearing": "262.072144537292"
}

* 403 - Unauthorized

# Create:
 
**Route:** /activities/create

**Request:** POST

**Body:**

calendar - array of raw timestamps (can change, if needed)

{

        "image": "base64 of image",

        "title": "ff",

        "price": 222,

        "num_of_bookings": 22,

        "address": "sd",

        "detailed_address": "detailed_address",

        "description": "dsds",

        "category": "cat",

        "sub_category": "subcat",

        "calendar": ["year-MM-ddThh:mm:ss", ...],

        "rate": 4.8
}

**Results:**

* 200 - Ok:

{   
         "id": 8,

        "image_id": 33,

        "title": "ff",

        "price": 222,

        "num_of_bookings": 22,

        "address": "sd",
 
        "detailed_address": "detailed_address",

        "description": "dsds",

        "created_at": "2017-08-11T15:19:33.747Z",

        "updated_at": "2017-08-11T15:19:33.747Z",

        "user_id": 22,

        "calendar": [],

        "rate": 4.8

}


# Update:
 
**Route:** /activities/update/<activity_id>

**Request:** PUT

**Headers:** [Authorization: token]

**Body:**

{

        "image": "base64 of image",

        "title": "ff",

        "price": 222,

        "num_of_bookings": 22,

        "address": "sd",

        "detailed_address": "detailed_address",

        "description": "dsds",

        "calendar": ["year-MM-ddThh:mm:ss", ...],

        "rate": 4.8
}

**Results:**

* 200 - Ok:

{   
         "id": 8,

        "image_id": 33,

        "title": "ff",

        "price": 222,

        "num_of_bookings": 22,

        "address": "sd",

        "detailed_address": "detailed_address",

        "description": "dsds",

        "category": "cat",

        "sub_category": "subcat",

        "created_at": "2017-08-11T15:19:33.747Z",

        "updated_at": "2017-08-11T15:19:33.747Z",

        "user_id": 22,

        "calendar": [],

        "rate": 4.8

}

* 403 - Forbidden

# Delete:
 
**Route:** /activities/delete/<activity_id>

**Request:** DELETE

**Headers:** [Authorization: token]

**Results**

* 204 - OK
* 403 - Forbidden
* 404 - Not found

# Rate:
**Route:** /activities/rate

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

rate - from 1 to 5

{

"activity_id" : 1

"rate" : 3

}

**Results:**

* 200 - Ok

* 403 - Forbidden

* 422 - Wrong parameters or already voted, see error

# Unrate:
**Route:** /activities/unrate

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

"activity_id" : 1

}

**Results:**

* 204 - Ok
* 403 - Forbidden
* 422 - Wrong parameters
