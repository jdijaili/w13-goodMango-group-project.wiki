# API Routes 
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Bookshelves
 * A logged in user can create/update/delete a bookshelf and delete a manga on the bookshelf with visible confirmation without causing a refresh/redirect.
   * `POST /api/bookshelves`
   * `PUT /api/bookshelves/:id` 
   * `DELETE /api/bookshelves/:id` 
   * `DELETE /api/bookshelves/:id/mangas/:id` 

## Reviews
 * A logged in user can create/update/delete a review from a specific manga's page with visible confirmation without causing a refresh/redirect.
   * `POST /api/reviews`
   * `PUT /api/reviews/:id`
   * `DELETE /api/reviews/:id`

## Votes
 * A logged in user can vote on a manga with visible confirmation without causing a refresh/redirect.
   * `POST /api/mangas/:id/votes`
   * `PUT /api/mangas/:id/votes`