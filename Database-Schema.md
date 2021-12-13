`<iframe width="560" height="315" src='https://dbdiagram.io/embed/61aff2d28c901501c0e59fc9'> </iframe>`

## `mangas`
| column name | data type | constraints|
|-------------|-----------|------------|
| id | integer | not null, primary key |
| title | varchar | not null |
| imgSrc | varchar | not null |
| author | varchar | not null |
| description | text | not null |
| year | integer | not null |

## `votes`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null |
| mangaId | integer | not null |
| vote | boolean |  |
* `mangaId` references `mangas` table
* `userId` references `users` table


## `users`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| username | varchar | not null |
| password | varchar | not null |
| email | varchar | not null |


## `reviews`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null |
| mangaId | integer | not null |
| review | text | not null |
* `mangaId` references `mangas` table
* `userId` references `users` table


## `bookshelves`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null |
| name | varchar | not null |
* `userId` references `users` table


## `mangaBookshelfJoin`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| mangaId | integer | not null |
| bookshelfId | integer | not null |
* `mangaId` references `mangas` table
* `bookshelfId` references `bookshelves` table

## `genres`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| name | varchar | not null |

## `mangaGenreJoin`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| mangaId | integer | not null |
| genreId | integer | not null |
* `mangaId` references `mangas` table
* `genreId` references `genres` table


