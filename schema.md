
# Users table
|column name | data type | details|
| --- | --- | --- |
|id|integer|not null, primary key|
|username|string|not null, indexed|
|password_digest|string|not null, indexed|
|session_token|string|not null, indexed|

***
# Cards
|column name | data type | details|
| --- | --- | --- |
|id|integer|not null, primary key|
|front|string|not null|
|back|string|not null|

# Decks
|column name | data type | details|
| --- | --- | --- |
|id|integer|not null, primary key|
|title|string|not null|
|author_id|integer|not null, indexed foreign key|
|category_id|integer|not null, indexed foreign key|

# Categories
|column name | data type | details|
| --- | --- | --- |
|id|integer|not null, primary key|
|title|string|not null|