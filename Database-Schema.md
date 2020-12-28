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
* Sequelize `belongsToMany` `UserFriends` association through `UserLists`

## `FriendsLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
userId | integer | not null, foreign key
userFriendsId | integer | not null, foreign key
* Sequelize Join Table between `Users` and `FriendsLists`

## `UserFriends`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
userId | integer | not null, foreign key
* Sequelize `belongsToMany` `Users` association through `UserLists`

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

## `FicLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
privateStatus | boolean | not null
readStatus | boolean | not null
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

## `SeriesLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null

## `Series`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
seriesName | string(50) | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `Fics` association through `SeriesLists`

## `Reviews`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
UserId | integer | not null, foreign key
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
