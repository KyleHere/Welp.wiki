https://dbdiagram.io/d/60d0d4830c1ff875fcd5d16e (Placeholder)

# **Database Schema**

## `users`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| username     | string     | not null, unique          |
| firstName    | string     | not null                  |
| lastName     | string     | not null                  |
| email        | string     | not null, unique          |
| hashedPassword | string     | not null                  |



## `reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| businessId  | int       | not null, foreign key |
| rating      | integer   | not null              |
| reviewText  | textarea  | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

* `userId` references `users` table
* `businessId` references `business` table

## `business`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| ownerId      | string     | not null, unique          |
| title        | string     | not null                  |
| description  | textarea | not null                    |
| createdAt    | datetime | not null                    |
| updatedAt    | datetime | not null                    |

* `ownerId` references `users` table

## `maps`
| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| businessId   | string     | not null, unique          |
| lat          | string     | not null                  |
| lng          | textarea   | not null                  |
| address      | varchar    | not null                  |
| city         | varchar    | not null                  |
| state        | varchar    | not null                  |
| zipCode      | varchar    | not null                  |

* `businessId` references `business` table