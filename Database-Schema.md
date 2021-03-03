##  `Users`
| Column Name                     | Data Type            | Details             |
| ------------------------------- | -------------------- |-------------------- |
| **id**                          | **serial**           | **PK**, not null    |
| first_name                      | string(50)           | not null            |
| last_name                       | string(50)           | not null            |
| email                           | string(255)          | unique, not null    |                       
| hashed_password                 | string(255)          | not null            |
| charity_id                      | integer              | **FK**, not null    |
| createdAt                       | dateTime             | not null            |
| updatedAt                       | dateTime             | not null            |

### Associations
- `Users` belongsTo `Charities` via `charity_id`
- `Users` hasMany `Orders` via `user_id`

##  `Businesses`
| Column Name                     | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| name                            | string(100)          | not null             | 
| description                     | string(2000)         | not null             |
| img_url                         | string(255)          | not null             |
| rating                          | float                |                      |
| type                            | string(20)           |                      |
| address                         | string(100)          | not null             |
| city                            | string(50)           | not null             |
| state                           | string(2)            | not null             |
| zip                             | integer              | not null             |
| longitude                       | float                |                      |
| latitude                        | float                |                      |
| createdAt                       | dateTime             | not null             |
| updatedAt                       | dateTime             | not null             |

### Associations
- `Businesses` hasMany `Items` via `business_id`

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
| createdAt                       | dateTime             | not null             |
| updatedAt                       | dateTime             | not null             |

### Associations
- `Items` belongsTo `Businesses` via `business_id`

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

### Associations
- `Charities` hasMany `Users` via `charity_id`

##  `Orders`
| Column Name                     | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| user_id                         | int                  | **FK**, not null     |
| amount_paid                     | float                | not null             |
| donation_amount                 | float                | not null             |
| createdAt                       | dateTime             | not null             |
| updatedAt                       | dateTime             | not null             |

### Associations
- `Orders` hasMany `Items` via `Order_Items` 


##  `Order_Items` (JOIN)
| Column Name                     | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| user_id                         | int                  | **FK**, not null     |
| item_id                         | int                  | **FK**, not null     |