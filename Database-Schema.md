##  `Users`
| Column Name                     | Data Type            | Details             |
| ------------------------------- | -------------------- |-------------------- |
| **id**                          | **serial**           | **PK**, not null    |
| first_name                      | varchar(50)          | not null            |
| last_name                       | varchar(50)          | not null            |
| email                           | varchar(255)         | unique, not null    |                       
| hashed_password                 | varchar(60)          | not null            |
| charity_id                      | int                  |                     |
| createdAt                       | timestampz           | not null            |
| updatedAt                       | timestampz           | not null            |

###Associations
- `User` belongs to `Charities` via `charity_id`
* User hasMany Reciepts via reciept_id

| `Businesses`                    | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| name                            | varchar(100)         | not null             | 
| description                     | varchar(2000)        | not null             |
| img_url                         | varchar(255)         | 
| createdAt                       | timestampz           | not null             |
| updatedAt                       | timestampz           | not null             |