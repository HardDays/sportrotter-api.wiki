# Get: 

**Route:** /messages/get/<message_id>

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   

        "id": 1,

        "title": "kek",

        "body": "fdfdddf",

        "created_at": "2017-08-10T15:44:12.260Z",

        "updated_at": "2017-08-10T11:00:30.255Z",

        "from_id": 1,
 
        "to_id": 2,

        "is_read": "true"

}

* 403 - Forbidden

* 404 - Not found

# Get History

**Route:** /messages/get_history

**Request:** GET

**Params:** ?limit=2&offset=10&user_id=1

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   

   [

      {

        "id": 1,

        "name": "kek",

        "body": "fdfdddf",

        "created_at": "2017-08-10T15:44:12.260Z",

        "updated_at": "2017-08-10T11:00:30.255Z",

        "from_id": 1,
 
        "to_id": 2,

        "is_read": "true"
      },
   ]

}

* 403 - Forbidden

# Get Messaged Users

**Route:** /messages/get_messaged_users

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

id == user_id

{   

   [

      {

        "id": 1,

        "name": "kek",

        "last_date": "2017-08-10T15:44:12.260Z",

        "has_unread": true

      },

   ]

}

* 403 - Forbidden

# Get Sent

**Route:** /messages/get_sent

**Request:** GET

**Params:** ?to=1

**Params:** ?limit=2&offset=10

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   

   [

      {

        "id": 1,

        "title": "kek",

        "body": "fdfdddf",

        "created_at": "2017-08-10T15:44:12.260Z",

        "updated_at": "2017-08-10T11:00:30.255Z",

        "from_id": 1,
 
        "to_id": 2,

        "is_read": "true"
      },
   ]

}

* 403 - Forbidden

# Get Received

**Route:** /messages/get_received

**Request:** GET

**Params:** ?from=1

**Params:** ?limit=2&offset=10

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   

   [

      {

        "id": 1,

        "title": "kek",

        "body": "fdfdddf",

        "created_at": "2017-08-10T15:44:12.260Z",

        "updated_at": "2017-08-10T11:00:30.255Z",

        "from_id": 1,
 
        "to_id": 2,

        "is_read": "true"
      },
   ]

}

* 403 - Forbidden

# Mark message as read

**Route:** /messages/mark_read/<message_id>

**Request:** POST

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

* 403 - Unauthorized

* 404 - Not found

# Mark all user messages as read

**Route:** /messages/mark_all_read/<from_id>

**Request:** POST

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

* 403 - Unauthorized

* 404 - Not found

# Create:
 
**Route:** /messages/create

**Request:** POST

**Body:**

{   

   "title": "kek",

   "body": "pass",
    
   "to_id": 1
 
}

**Results:**

* 200 - Ok:

{   
       
        "id": 1,

        "title": "kek",

        "body": "fdfdddf",

        "created_at": "2017-08-10T15:44:12.260Z",

        "updated_at": "2017-08-10T11:00:30.255Z",

        "from_id": 1,
 
        "to_id": 2,

        "is_read": "true"
}

* 403 - Forbidden