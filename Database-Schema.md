![FocusSpace](https://user-images.githubusercontent.com/90008924/154189531-47a2897d-bd1d-4757-ae73-8e8e5027ff65.png)
[DB Digram](https://dbdiagram.io/d/620b47ac85022f4ee5957b3f)
## Users
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| username | string(32) | not null, unique |
| email | string(32) | not null, unique |
| passwordHash | binary | not null |
| bio | text(256) | |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |


## Places
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| name | varchar(64) | not null |
| description| varchar(256) | not null |
| address | varchar | not null |
| city | varchar | not null |
| state | varchar | not null |
| zip_code | int | not null |
| price | decimal | not null |
| guests | int | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* `user_id` references `users.id`  

## Bookings
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| place_id| integer | not null, foreign key |
| date| date | not null |
| time | time | not null |
| duration | int| not null |
| guests | int | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* `user_id` references `users.id`  
* `place_id` references `places.id`  

## Reviews
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| place_id| integer | not null, foreign key |
| review | varchar(256)| 
| rating | int | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* `user_id` references `users.id`  
* `place_id` references `places.id`  


## Images
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| place_id| integer | not null, foreign key |
| url | varchar | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* `place_id` references `places.id`  

