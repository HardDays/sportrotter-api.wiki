# Get all: 
**Route:** /comments/get_all

**Request:** GET

**Params:** Example: ?offset=1&limit=10&user_id=1&activity_id=1

**Results:**

* 200 - Ok:

[

  {

    "id": 3,

    "user_id": 32,

    "activity_id": 10,

    "title": "bbb",

    "body": "aaa",

    "created_at": "2017-09-18T14:41:17.002Z",

    "updated_at": "2017-09-18T14:41:17.002Z"
  
  }

]

* 401 - Unauthorized

* 403 - Forbidden

# Get
**Route:** /comments/get/<comment_id>

**Request:** GET

**Results:**

* 200 - Ok

{
    "id": 3,

    "user_id": 32,

    "activity_id": 10,

    "title": "bbb",

    "body": "aaa",

    "created_at": "2017-09-18T14:41:17.002Z",

    "updated_at": "2017-09-18T14:41:17.002Z"

}

# Create:
**Route:** /comments/create

**Request:** POST

**Headers:** [Content-Type: application/json]

**Body:**

{

    "activity_id": 10,

    "title": "bbb",

    "body": "aaa",

}

**Results:**

* 201 - Created

{

    "id": 3,

    "user_id": 32,

    "activity_id": 10,

    "title": "bbb",

    "body": "aaa",

    "created_at": "2017-09-18T14:41:17.002Z",

    "updated_at": "2017-09-18T14:41:17.002Z"

}

* 422 - Wrong parameters


# Delete:
**Route:** /comments/delete/<comment_id>

**Request:** DELETE

**Headers:** [Content-Type: application/json]

**Body:**

{

    "activity_id": 10,

    "title": "bbb",

    "body": "aaa",

}

**Results:**

* 200 - Ok

{

  "success":true

}

* 403 - Forbidden
* 422 - Wrong parameters
