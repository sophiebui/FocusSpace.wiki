![Focusbnb](https://user-images.githubusercontent.com/90008924/154125879-e2a61019-b88a-4c73-8e9b-9d42387eb49b.png)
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
| start_date| datetime | not null |
| end_date| datetime | not null |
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

* `user_id` references `users.id`  
* `place_id` references `places.id`  

