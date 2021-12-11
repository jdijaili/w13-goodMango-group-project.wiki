# User-facing routes

## `/login`

**Log in page**

This page displays a log in form 
  * `GET /login`
  * `POST /login`

## `/signup`

**Sign up page**

This page displays a sign up form 
  * `GET /signup`
  * `POST /signup`

## `/`

**Home page**

For not logged in users, this page will display the navbar that has the login and sign up buttons and the splash page. 

For logged in users, this page will display a list of 10 top mangas as well as a nav bar. 
  * `GET /`
  * `GET /bookshelves`
  * `GET /mangas`

## `nav bar`

For logged in users, this nav bar will display on **every page** and will display a 'My Books" button that takes the to the bookshelves page, a "Browse" button that will take the user to the mangas page, and a logout button.  
  * `GET /`
  * `GET /bookshelves`
  * `GET /mangas`

## `/bookshelves`

**Bookshelves page**

For logged in users, they can view a page that will display all mangas available in the database as well as a nav bar. 
  * `GET /`
  * `POST /bookshelves`
  * `PUT /bookshelves/:id`
  * `DELETE /bookshelves/:id`
  * `DELETE /bookshelves/:id/mangas/:id`

## `/mangas`

**Mangas page**

For logged in users, they can view a page that will display all their bookshelves as well as a nav bar. 
  * `GET /mangas/:id`

## `/mangas/:id`

-- WORK IN PROGRESS -- 


