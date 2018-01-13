# Create password

Path: /vault/create

Method: POST

Action: create

In:

* _group: Group Name
* (parameters): Meta parameters

Out:

* _id: id of the created password

# Import password

Path: /vault/create

Method: POST

Action: import

In:

* _group: Group name
* _password: Encoded password
* (parameters): Meta parameter

Out:

* _id: id of the created password

# Read password

Path: /vault/password/{id}

Method: GET

In:

* target: Name of the requested target

Out:

* Encoded password
