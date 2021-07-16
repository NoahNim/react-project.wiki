# Database

## users

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| name  | string(30)    | not null    |
| email    | string(250)     | not null, unique   |
| hashedPassword | string.binary | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## albums

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| name  | string(50)    | not null    |
| userId   | integer     | not null, foreignKey  |
| imageId   | integer     | not null, foreignKey  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## photos

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| name  | string(50)    | not null    |
| imgUrl   | string(255) | not null  |
| userId   | integer     | not null, foreignKey  |
| albumId   | integer     | not null, foreignKey  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## comments

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| name  | string(50)    | not null    |
| content   | text     | not null  |
| userId   | integer     | not null, foreignKey  |
| photoId   | integer     | not null, foreignKey  |
| created_at | datetime | not null |
| updated_at | datetime | not null |