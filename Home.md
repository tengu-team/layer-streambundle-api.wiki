# API-Documentation 

## **/** 
#### **Request type**: GET
* **Description**:
  Returns Api information
* **Required headers**:
  - Content-Type:application/json
* **Successful response**:
  - code: 200
  - message:

```json
{
"Version": "0.1.0", 
 "Name":"Streambundle-api"
}
```

## **/users** 
#### **Request type**: GET
* **Description**:
  Returns all the Stackoverflow users that are available in MongoDB.
* **Required headers**:
  - Content-Type:application/json
* **Successful response**:
  - code: 200
  - message:

```json
[
"User1",
"User2",
"User3"
]
```


## **/users/[User]** 
#### **Request type**: GET
* **Description**:
  Returns information about user [User].
* **Required headers**:
  - Content-Type:application/json
* **Successful response**:
  - code: 200
  - message:

```json
[
"User1",
"User2",
"User3"
]
```


## **/users/[User]/topics** 
#### **Request type**: GET
* **Description**:
  Returns all the topics that were created by [User].
* **Required headers**:
  - Content-Type:application/json
* **Successful response**:
  - code: 200
  - message:

```json
[
"User1",
"User2",
"User3"
]
```


## **/tags** 
#### **Request type**: GET
* **Description**:
  Returns all the tags that have been used on Stackoverflow for the received topics.
* **Required headers**:
  - Content-Type:application/json
* **Successful response**:
  - code: 200
  - message:

```json
[
"Tag1",
"Tag2",
"Tag3"
]
```

## **/tags/[tag]** 
#### **Request type**: GET
* **Description**:
  Returns all the topics that are relevant to this [tag].
* **Required headers**:
  - Content-Type:application/json
* **Successful response**:
  - code: 200
  - message:

```json
[
"Tag1",
"Tag2",
"Tag3"
]
```