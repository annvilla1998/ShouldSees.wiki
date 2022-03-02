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
| listName    | varchar   | not null                |
| userId      | integer   | references users (users.id)  |

Shows
| column name  | data type | details                                 |
|--------------|-----------|-----------------------------------------|
| id           | integer   | not null, primary key                   |
| image        | varchar   | not null                                |
| releaseDate  | date      | not null                                |
| criticRating | numeric   | (2,1)                                   |
| name         | varchar   | not null                                |
| description  | text      | not null                                |
| cast         | text      | not null                                |
| genre        | varchar   | not null                                |

Reviews
| column name | data type | details                     |
|-------------|-----------|-----------------------------|
| id          | integer   | not null, primary key       |
| content     | text      | not null                    |
| userId      | integer   | references Users (user.id)  |
| showsId     | integer   | references Shows (shows.id) |
| rating      | numeric   | (2,1)                       |

MyShowListShows
| column name  | data type | details                              |
|--------------|-----------|--------------------------------------|
| id           | integer   | not null, primary key                |
| myShowListId | integer   | references myShowList (myShowList.id)|
| showsId      | integer   | references Shows (shows.id)          |


![image](https://user-images.githubusercontent.com/89059894/156280045-3e9fd3c9-9ded-401b-adc7-8fcf50413057.png)

