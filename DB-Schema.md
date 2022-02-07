## Users

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| userName | varchar | not null, unique |
| email | varchar | not null, unique |
| hashedPassword | varchar | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## Spots

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| userId | int | not null, foreign key |
| address | varchar | not null |
| city | varchar | not null |
| state | varchar | not null |
| country | varchar | not null |
| lat | decimal | not null |
| lng | decimal | not null |
| name | varchar | not null |
| price | decimal | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* userId references **users** table

## Reviews

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| userId | int | not null, foreign key |
| spotId | int | not null, foreign key |
| review | text | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* userId references **users** table
* spotId references **spots** table

## Images

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| spotId | int | not null, foreign key |
| url | varchar | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* spotId references **spots** table

## Bookings

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| spotId | int | not null, foreign key |
| userId | int | not null, foreign key |
| startDate | datetime | not null |
| endDate | datetime | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* spotId references **spots** table
* userId references **users** table