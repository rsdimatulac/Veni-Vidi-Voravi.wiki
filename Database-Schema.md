[[/images/Veni-Vidi-Voravi.png|Database Schema]]

## `Users`
| **Column Name** | **Data Type** | **Details** |
|-----------------|---------------|-------------|
| `id` | integer | serial, not null, primary key |
| firstName | varchar | |
| lastName | varchar | |
| emailAddress | varchar | |
| about | text | |
| hashedPW | varchar | |

- A `user` **.hasMany** `stories`
- A `user` **.hasMany** `comments`
- A `user` **.hasMany** `claps`

## `Stories`
| **Column Name** | **Data Type** | **Details** |
|-----------------|---------------|-------------|
| `id` | integer | serial, not null, primary key |
| storyTitle | varchar | | 
| imageSource | varchar | |
| storyContent | varchar | | 
| userId | integer | |

- A `story` **.belongsTo** `user`
- A `story` **.hasMany** `comments`
- A `story` **.hasMany** `claps`
- FOREIGN KEY `userId` REFERENCES `Users(id)`

## Comments 
| **Column Name** | **Data Type** | **Details** |
|-----------------|---------------|-------------|
| `id` | integer | serial, not null, primary key |
| userId | integer | |
| commentContent | varchar | | 
| storyId | integer | | 

- A `comment` **.belongsTo** `user`
- A `comment` **.belondsTo** `story`
- FOREIGN KEY `userId` REFERENCES `Users(id)`
- FOREIGN KEY `storyId` REFERENCES `Stories(id)`

## Claps
| **Column Name** | **Data Type** | **Details** |
|-----------------|---------------|-------------|
| `id` | integer | serial, not null, primary key |
| storyId | integer | |
| userId | integer | | 
| isClapped | boolean | | 

- A `clap` **.belongsTo** `user`
- A `clap` **.belongsTo** `story`
- FOREIGN KEY `storyId` REFERENCES `Stories(id)`
- FOREIGN KEY `userId` REFERENCES `Users(id)`


## Follows 
| **Column Name** | **Data Type** | **Details** |
|-----------------|---------------|-------------|
| `id` | integer | serial, not null, primary key |
| userId | integer | | 
| followedUserId | integer | |

**idk how these point to other tables tbh**
