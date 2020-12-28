Schema for PostgresQL using Sequelize ORM

## `Users`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
userName | varchar(50) | not null, unique
email | varchar(50) | not null, unique
hashedPassword | string | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* unique on `username`
* unique on `email`
* Sequelize `belongsToMany` `FicLists` association through `FicShelves`
* Sequelize `hasMany` `Reviews` association
* Sequelize `hasMany` `ReadStatuses` association
* Sequelize `belongsToMany` `UserFriends` association through `UserLists`

## `Fics`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
title | varchar(100) | not null
synopsis | string | not null, unique
authorListsId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `Authors` association through `AuthorLists`
* Sequelize `belongsToMany` `Users` association through `FicShelves`
* Sequelize `belongsToMany` `FicLists` association through `FicShelves`
* Sequelize `belongsToMany` `Series` association through `SeriesLists`
* Sequelize `hasMany` `Reviews` association
* Sequelize `belongsTo` `ReadStatuses` association

## `FicLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
readStatus | boolean | not null
privateStatus | boolean | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `Fics` association through `FicShelves`

## `FicShelves`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
shelfName | string(50) | not null
userId | integer | not null, foreign key
ficListId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null

## `Reviews`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
userId | integer | not null, foreign key
rating | integer | not null
review | string | not null, unique
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsTo` `Fics` association
* Sequelize `belongsTo` `Users` association

## `Authors`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
authorName | varchar(50) | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `Fics` association through `AuthorLists`

## `AuthorLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
authorId | integer | not null
ficId | integer | not null
createdAt | datetime | not null
updatedAt | datetime | not null

## `LinkLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null
link | string | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsTo` `Fics` association through `ListJoins`

## `ReadStatuses`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null
userId | integer | not null
readStatus | boolean | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsTo` `Users` association
* Sequelize `hasMany` `Fics` association

## `Database Schema Diagram`
![database schema diagram](https://i.imgur.com/ui6lbv9.png)
