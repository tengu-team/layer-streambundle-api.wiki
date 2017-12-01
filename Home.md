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
    {
        "URL": "https://stackoverflow.com/users/9039313/rolo",
        "Summary": "I have the following dataframe (df) in python:\n\nX1  X2  Y1  Y2  X   YInt\n10  20  0.6 1   17  ???\n5   50  0.4 1   9   ???\nI'm trying to add a new column (YInt) to that dataframe, which evaluates the  ...",
        "Title": "Row-wise Interpolation in dataframe using interp1d – stackoverflow.com",
        "Tags": [
            {
                "scheme": "http://stackoverflow.com/feeds/tags",
                "term": "python",
                "label": null
            },
            {
                "scheme": "http://stackoverflow.com/feeds/tags",
                "term": "pandas",
                "label": null
            },
            {
                "scheme": "http://stackoverflow.com/feeds/tags",
                "term": "scipy",
                "label": null
            },
            {
                "scheme": "http://stackoverflow.com/feeds/tags",
                "term": "interpolation",
                "label": null
            }
        ],
        "Published": "2017-12-01T13:53:15Z",
        "_id": {
            "$oid": "5a215f423531032e3321019d"
        }
    }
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
    {
        "Author": "FlexxyFlex",
        "_id": {
            "$oid": "5a215f423531032e332101ae"
        },
        "URL": "https://stackoverflow.com/users/9036852/flexxyflex",
        "Title": "Printing invalid data to table as blank, and placing the error messages next to each incorrect line – stackoverflow.com",
        "Published": "2017-12-01T13:25:35Z",
        "other_tags": [],
        "Summary": "Ok, so the last thread i made (Checking each line of data in a text file and identifying invalid data) recieved some wonderful answers which actually helped me a tonne! However, after implementing a  ..."
    },
    {
        "Author": "Ramiz Ansari",
        "_id": {
            "$oid": "5a215f423531032e3321019a"
        },
        "URL": "https://stackoverflow.com/users/4683185/ramiz-ansari",
        "Title": "Java - Sort an array with Extreme Minimum or maximun values – stackoverflow.com",
        "Published": "2017-12-01T13:46:26Z",
        "other_tags": [],
        "Summary": "I want to get the maximum or minimum values from an Arraylist.\n\nFor example I have follwing values in my Arraylist,\n1.22 , 2.55 , 6.00 , 3.00 , 4.77 , 9.88 , 7.23 , 8.22 \n\nI would like to get it ..."
    },
    {
        "Author": "LetsamrIt",
        "_id": {
            "$oid": "5a21664b3531032e332101ce"
        },
        "URL": "https://stackoverflow.com/users/1652954/letsamrit",
        "Title": "how to force a subcalss to provide specific data within an overidden method – stackoverflow.com",
        "Published": "2017-12-01T14:24:33Z",
        "other_tags": [
            "javascript"
        ],
        "Summary": "I have a base class called Feature, and another two classes Feature1 which is extension to the base calss.\nin other words, Feature1 extends Feature as shown in the code.\n\nwhat i want to do is, since  ..."
    },
    {
        "Author": "Neelam Chakraborty",
        "_id": {
            "$oid": "5a2168a43531032e33210211"
        },
        "URL": "https://stackoverflow.com/users/9039547/neelam-chakraborty",
        "Title": "Find String 2017 from a given string=\"Date-01-2017\" – stackoverflow.com",
        "Published": "2017-12-01T14:33:54Z",
        "other_tags": [],
        "Summary": "I have a String str=\"Date-01-2017\",  How can i print 2017 only from this string? \n\nI don't know how to split and get the return as 2017."
    },
    {
        "Author": "user1589716",
        "_id": {
            "$oid": "5a2168a43531032e33210237"
        },
        "URL": "https://stackoverflow.com/users/1589716/user1589716",
        "Title": "java generic object istance of generic class – stackoverflow.com",
        "Published": "2017-12-01T13:49:42Z",
        "other_tags": [],
        "Summary": "I have this situation:\n\nI receive a string from JSon file and I parse it correclty into a list, so at the end I have a list of myObject\n\nI want create a generic method to search one thing into this  ..."
    }
]
```