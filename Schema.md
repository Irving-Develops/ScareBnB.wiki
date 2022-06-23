# DB Diagram
<img width="496" alt="Screen Shot 2022-06-23 at 3 50 25 PM" src="https://user-images.githubusercontent.com/96028000/175397437-3ab94bcd-4ab0-4683-90df-87c00dd5d5da.png">

## Users Table

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | varchar   | not null, unique      |
| email           | email     | not null, unique      |
| hashed_password | varchar   | not null              |
| createdAt       | timestamp | not null              |
| updatedAt       | timestamp | not null              |

## Spots Table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, unique      |
| address     | varchar   | not null, unique      |
| city        | varchar   | not null              |
| state       | varchar   | not null              |
| country     | varchar   | not null              |
| name        | varchar   | not null, unique      |
| price       | decimal   | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

* userId references User Table

## Bookings Table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| spotId      | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key |
| startDate   | datetime  | not null, unique      |
| endDate     | datetime  | not null, unique      |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

* spotId references Spots Table
* userId references Users Table

## Reviews Table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| spotId      | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key |
| review      | varchar   | not null              |
| rating      | integer   | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

* spotId references Spots Table
* userId references Users Table

## Images Table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| spotId      | integer   | not null, foreign key |
| url         | varchar   | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

* spotId references Spots Table