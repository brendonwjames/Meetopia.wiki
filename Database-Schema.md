![Database Tables](https://dbdiagram.io/d/61fdb69385022f4ee5405c45)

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

## venues
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| name | string | not null |
| address | string | not null |
| city | string | not null |
| state | string | not null |
| zipcode | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## rsvps
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| eventId | integer | ref: > eventId |
| userId | integer | ref: > userId |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## groups
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| name | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## groups
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| userId | integer | ref: > userId |
| groupId | integer | ref: > groupId |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |