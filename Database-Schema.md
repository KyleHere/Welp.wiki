https://dbdiagram.io/d/60d0d4830c1ff875fcd5d16e 

# **Database Schema**

## `users`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| username     | string     | not null, unique          |
| email        | string     | not null, unique          |
| hashedPassword| string    | not null                  |
| createdAt    | timestamp  | not null                  |
| updatedAt    | timestamp  | not null                  |



## `reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| businessId  | integer   | not null, foreign key |
| rating      | integer   | not null              |
| reviewText  | string    | not null              |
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
| description  | string     | not null                  |
| lat          | string     | not null                  |
| lng          | string     | not null                  |
| address      | string     | not null                  |
| city         | string     | not null                  |
| state        | string     | not null                  |
| zipCode      | string     | not null                  |
| createdAt    | datetime   | not null                    |
| updatedAt    | datetime | not null                    |

* `ownerId` references `users` table
