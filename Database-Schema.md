[[/images/Veni-Vidi-Voravi.png|Database Schema]]

## `Users`
| **Column Name** | **Data Type** | **Details**                   | 
|-----------------|---------------|-------------------------------|
| `id`            | integer       | serial, not null, primary key |
| firstName       | string(50)    | not null                      |
| lastName        | string(50)    | not null                      |
| emailAddress    | string(75)    | not null, unique              |
| about           | text          | not null                      |
| hashedPW        | string.binary | not null                      |

- A `user` **.hasMany** `stories`
- A `user` **.hasMany** `comments`
- A `user` **.hasMany** `claps`
- A `user` **.hasMany** `followedUserId`

## `Stories`
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| `id`            | integer       | serial, not null, primary key |
| title      | string(100)   | not null                      | 
| imageSrc     | string        | not null                      |
| content    | text          | not null                      | 
| userId          | integer       | not null, foreignKey          |

- A `story` **.belongsTo** `user`
- A `story` **.hasMany** `comments`
- A `story` **.hasMany** `claps`
- FOREIGN KEY `userId` REFERENCES `Users(id)`

## Comments 
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| `id`            | integer       | serial, not null, primary key |
| userId          | integer       | not null, foreignKey          |
| commentContent  | string(280)   | not null                      | 
| storyId         | integer       | not null, foreignKey          | 

- A `comment` **.belongsTo** `user`
- A `comment` **.belongsTo** `story`
- FOREIGN KEY `userId` REFERENCES `Users(id)`
- FOREIGN KEY `storyId` REFERENCES `Stories(id)`

## Claps
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| `id`            | integer       | serial, not null, primary key |
| storyId         | integer       | not null, foreignKey          |
| userId          | integer       | not null, foreignKey          |  

- A `clap` **.belongsTo** `user`
- A `clap` **.belongsTo** `story`
- FOREIGN KEY `storyId` REFERENCES `Stories(id)`
- FOREIGN KEY `userId` REFERENCES `Users(id)`


## Follows 
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| `id`            | integer       | serial, not null, primary key |
| userId          | integer       | not null, foreignKey          | 
| followedUserId  | integer       | not null, foreignKey          |

- A `user` **.hasMany** `followedUserId`
- A `followedUserId` **.hasMany** `user`
- A `followedUserId` **.belongsTo** `user`
- FOREIGN KEY `userId` REFERENCES `Users(id)`
- FOREIGN KEY `followedUserId` REFERENCES `Users(id)`

