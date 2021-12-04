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
|      likes     |  array[] |   contains all of a users "Like"s  |
|    requests    |  array[] | contains all of a users "Request"s |