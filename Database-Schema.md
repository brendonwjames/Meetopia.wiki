## users
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| userName | string | not null |
| email | string | not null |
| hashedPassword | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## events
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| hostId | integer | ref: > hostId |
| venueId | integer | ref: > venueId |
| categoryId | integer | ref: > categoryId |
| name | string | not null |
| date | datetime | not null |
| capacity | integer |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |