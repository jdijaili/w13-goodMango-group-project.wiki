[Database Diagram](https://dbdiagram.io/embed/61aff2d28c901501c0e59fc9)

## `mangas`
| column name | data type | constraints|
|-------------|-----------|------------|
| id | integer | not null, primary key |
| title | varchar | not null |
| imgSrc | varchar | not null |
| author | varchar | not null |
| description | text | not null |
| year | integer | not null |


## `users`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| username | varchar(50) | not null |
| hashedPassword | STRING.BINARY | not null |
| email | varchar(255) | not null, unique |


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

## `votes`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null |
| mangaId | integer | not null |
| vote | boolean |  |
* `mangaId` references `mangas` table
* `userId` references `users` table


