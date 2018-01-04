
# Users
|column name | data type | details|
| --- | --- | --- |
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|first_name|string|not null|
|lastname|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

***
# Cards
|column name | data type | details|
| --- | --- | --- |
|id|integer|not null, primary key|
|front|string|not null|
|back|string|not null|
|deck_id|integer|not null, indexed foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

# Decks
|column name | data type | details|
| --- | --- | --- |
|id|integer|not null, primary key|
|title|string|not null|
|author_id|integer|not null, indexed foreign key|
|category_id|integer|not null, indexed foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

# Categories
|column name | data type | details|
| --- | --- | --- |
|id|integer|not null, primary key|
|title|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|