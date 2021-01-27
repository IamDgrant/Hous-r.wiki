Schema for PostgresQL using Sequelize ORM

## Users

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| firstName      | string         | not null, 30 chars or less         |
| lastName       | string         | not null, 30 chars or less         |
| age            | int            | not null                           |
| email          | string         | not null, unique, 255 chars or less|
| hashedPassword | string         | not null, STRING.BINARY            |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |

### Model Associations:
* Sequelize `User` `hasMany` `models.comments`
* Sequelize `User` `hasMany` `models.photos`
* Sequelize `User` `belongsToMany` `models.photos` through `Photo_Albums` join table, `foreignKey: 'albumId'`

### Other details
* `hashedPassword` - type of STRING.BINARY in sequelize

## Albums

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| albumName      | string         | not null, 30 chars or less         |
| numberOfPhotos | int            | not null,                          |
| numberOfViews  | int            | not null                           |
| albumCreatedBy | int            | not null, FK Users.id              |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |

### Model Associations:
* Sequelize `Albums` `hasMany` `models.Photo` through Photo_Albums table
* Sequelize `Albums` `belongsToOne` `models.User`

## Photos 
| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| name           | string         | not null, unique, 30 chars or less |
| imgUrl         | string         | not null                           |
| location       | text           | not null                           |
| description    | text           | not null                           |
| adderId        | int            | not null, references Users table   |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |

### Model Associations:
* Sequelize `Photo` `belongsTo` `models.User`
* Sequelize `Photo` `hasMany` `models.Comment`
* Sequelize `Photo` `belongsToMany` `models.User` through `Photo_Albums` join table, `foreignKey: 'albumId'`

## Comments

| Attribute Name | Attribute Type |            Constraints           |
|:--------------:|:--------------:|:--------------------------------:|
| id             | int            | not null, primary key            |
| commentText    | text           | not null                         |
| photoId        | int            | not null, references Photos table|
| commentById    | int            | not null, references Users table |
| createdAt      | datetime       | not null                         |
| updatedAt      | datetime       | not null                         |

### Model Associations:
* Sequelize `Comment` `belongsTo` `models.User`
* Sequelize `Comment` `belongsTo` `models.Photo`

## Tags

| Attribute Name | Attribute Type |            Constraints           |
|:--------------:|:--------------:|:--------------------------------:|
| id             | int            | not null, primary key            |
| tagById        | int            | not null                         |
| tagName        | string         | not null,30 char or less, FK     |
| createdAt      | datetime       | not null                         |
| updatedAt      | datetime       | not null                         |

### Model Associations:
* Sequelize `Tags` `belongsTo` `models.User`

