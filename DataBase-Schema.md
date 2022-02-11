Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |
| email          | varchar   | not null, unique      |

MyShowLists
| column name | data type | details                      |
|-------------|-----------|------------------------------|
| id          | integer   | not null, primary key        |
| currWatch   | boolean   | default false                |
| watched     | boolean   | default false                |
| wantWatch   | boolean   | default false                |
| userId      | integer   | references users (users.id)  |

Shows
| column name  | data type | details                                 |
|--------------|-----------|-----------------------------------------|
| id           | integer   | not null, primary key                   |
| image        | varchar   | not null                                |
| releaseDate  | date      | not null                                |
| criticRating | numeric   | (2,1)                                   |
| name         | varchar   | not null                                |
| description  | text      |                                         |
| cast         | text      | not null                                |
| genre        | varchar   | not null                                |
| myShowListId | integer   | references myShowLists (myShowLists.id) |

Reviews
| column name | data type | details                     |
|-------------|-----------|-----------------------------|
| id          | integer   | not null, primary key       |
| content     | text      |                             |
| userId      | integer   | references Users (user.id)  |
| showsId     | integer   | references Shows (shows.id) |
| rating      | numeric   | (2,1)                       |

MyShowListShows
| column name  | data type | details                              |
|--------------|-----------|--------------------------------------|
| id           | integer   | not null, primary key                |
| myShowListId | integer   | references myShowList (myShowList.id) |
| showsId       | integer   | references Shows (shows.id)          |



