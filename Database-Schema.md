##  `Users`
| Column Name                     | Data Type            | Details             |
| ------------------------------- | -------------------- |-------------------- |
| **id**                          | **serial**           | **PK**, not null    |
| first_name                      | string(50)          | not null            |
| last_name                       | string(50)          | not null            |
| email                           | string(255)         | unique, not null    |                       
| hashed_password                 | string(255)         | not null            |
| charity_id                      | integer                  |                     |
| createdAt                       | dateTime           | not null            |
| updatedAt                       | dateTime           | not null            |

### Associations
- `User` belongs to `Charities` via `charity_id`
- `User` hasMany `Reciepts` via `reciept_id`

##  `Businesses`
| Column Name                     | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| name                            | string(100)          | not null             | 
| description                     | string(2000)         | not null             |
| img_url                         | string(255)          | not null             |
| rating                          | float                | not null             |
| address                         | string(100)          | not null             |
| city                            | string(50)           | not null             |
| state                           | string(2)            | not null             |
| zip                             | integer              | not null             |
| longitude                       | float                |                      |
| latitude                        | float                |                      |
| createdAt                       | dateTime             | not null             |
| updatedAt                       | dateTime             | not null             |

### Associations

##  `Items`
| Column Name                     | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| name                            | string(100)          | not null             | 
| description                     | string(2000)         | not null             |
| price                           | float                | not null             |
| business_id                     | int                  | **FK**, not null     |
| img_url                         | string(255)          | not null             |
| donation_percentage             | float                | not null             |


##  `Charities`
| Column Name                     | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| name                            | string(100)          | not null             | 
| description                     | string(2000)         | not null             |
| img_url                         | string(255)          | not null             |
| address                         | string(100)          | not null             |
| city                            | string(50)           | not null             |
| state                           | string(2)            | not null             |
| zip                             | integer              | not null             |
| longitude                       | float                |                      |
| latitude                        | float                |                      |
| createdAt                       | dateTime             | not null             |
| updatedAt                       | dateTime             | not null             |

##  `Orders`
| Column Name                     | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| user_id                         | int                  | **FK**, not null     |
| order_items_id                  | int                  | **FK**, not null     |
| amount_paid                     | float                | not null             |
| donation_amount                 | float                | not null             |
| createdAt                       | dateTime             | not null             |
| updatedAt                       | dateTime             | not null             |


##  `Order_Items`
| Column Name                     | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| user_id                         | int                  | **FK**, not null     |
| item_id                         | int                  | **FK**, not null     |