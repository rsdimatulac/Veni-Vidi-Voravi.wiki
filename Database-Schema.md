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

## `Stories`
| **Column Name** | **Data Type** | **Details** |
|-----------------|---------------|-------------|
| `id` | integer | serial, not null, primary key |
| storyTitle | varchar | | 
| imageSource | varchar | |
| storyContent | varchar | | 
| userId | integer | |

## Comments 
| **Column Name** | **Data Type** | **Details** |
|-----------------|---------------|-------------|
| `id` | integer | serial, not null, primary key |
| userId | integer | |
| commentContent | varchar | | 
| storyId | integer | | 

## Claps
| **Column Name** | **Data Type** | **Details** |
|-----------------|---------------|-------------|
| `id` | integer | serial, not null, primary key |
| storyId | integer | |
| userId | integer | | 
| isClapped | boolean | | 

## Follows 
| **Column Name** | **Data Type** | **Details** |
|-----------------|---------------|-------------|
| `id` | integer | serial, not null, primary key |
| userId | integer | | 
| followedUserId | integer | |