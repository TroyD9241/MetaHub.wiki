## User

|   Definition   | DataType |                Other               |
|:--------------:|:--------:|:----------------------------------:|
|       id       |  Integer |                 PK                 |
|    createdAt   | DateTime |          Defaults to "Now"         |
|      email     |  String  |               Unique               |
| hashedPassword |  String  |                                    |
|     company    |  String  |              Nullable              |
|    developer   |  Boolean |                                    |
|      role      |  String  |              Nullable              |
|       pfp      |  String  |              Nullable              |
|     resume     |  String  |              Nullable              |
|      likes     |  array[] |   Contains all of a users "Like"s  |
|    requests    |  array[] | Contains all of a users "Request"s |

## Request

|   Definition   | DataType |                Other                |
|:--------------:|:--------:|:-----------------------------------:|
|       id       |  Integer |                  PK                 |
|     title      |  String  |                                     |
| requestContent |  String  |                                     |
|     userId     |  Integer |               Nullable, Foreign-Key              |
|      likes     |  array[] | Contains a list of a requests likes |

## Like

| Definition | DataType |         Other         |
|:----------:|:--------:|:---------------------:|
|     id     |  Integer |           PK          |
|   userId   |  Integer | Nullable, Foreign-Key |
|  requestId |  Integer | Nullable, Foreign-Key |
