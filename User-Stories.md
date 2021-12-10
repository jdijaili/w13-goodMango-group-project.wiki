# Users
## Sign Up
  * As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the /signup page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid 
        entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Log In
  * As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
     * When I'm on the /login page:
       * I would like to be able to enter my email and password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the log-in form.
         * So that I can seamlessly access the site's functionality
     * When I enter invalid data on the log-in form:
       * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid 
         entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.

## Demo User 
  * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out 
  * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent Mangas.
        * So that I can easily log out to keep my information secure.

# Bookshelves 
## Create Bookshelves
  * As a logged in user, I want to be able to create new Bookshelves.
    * When I'm on the /bookshelves/new page: 
      * I can enter a name for my Bookshelve and submit.
        * I should have a new Bookshelve displayed dynamically. 

## View Bookshelves
  * As a logged in user, I can view my created bookshelves and have access to them.
  * Clicking on a bookshelve will show me a list of all my added Mangas for that bookshelve.
  * I can click on any Mangas in that list, and it should redirect me to that specific Manga page.

## Update Bookshelves
  * As a logged in user, I can update my bookshelves so that I can change the name of it.
  * On the /bookshelves page, there is a edit button next to each bookshelf where upon clicking, I can enter in a new/updated name in the input field and submit.
  * Upon submit, the updated bookshelf name should be dynamically updated.

## Delete Bookshelves
  * As a logged in user, I can remove my bookshelves so I can delete and organize my bookshelves
  * On the /bookshelves page, there is a delete button next to each bookshelf 
  * Clicking the delete button should dynamically remove the specified bookshelf off the list of bookshelf
endpoint /bookshelves/:id/delete

## Add Mangas
  * As a logged in user, I can add mangas to a specific bookshelf of mine so that I can add and organize it into my collection of manga.
  * On a specific manga page, there is a button to add a manga to a specific bookshelf of mine.
  * When I click this add button, the page has a dropdown form input that allows me to choose from a list of my bookshelves to add to and submit.
  * Upon submitting, I will receive a sucess message that my manga has been added to my bookself. 

## Delete Mangas
  * As a logged in user, I can remove manga(s) off of my bookshelves so that I can organize my manga collections.
  * On the a specific bookshelf page, there is a list of mangas where next to each one there is a button to remove the manga off that list.
  * Clicking it should dynamically remove the manga off the list of mangas in that bookshelf.

# Mangas
## Read
  * As a user, we can navigate to the Manga's page that displays top Manga's
    * So that I can browse the manga collection on the site
  * There should be a nav link to the /mangas page
  * There should be a clear display of mangas title with respective img files
  * Each manga should include a link to that manga's single resource page (/mangas/:id)

# Genres
## Read
  * As a user, I can navigate to a specific manga’s page and see a list of genres for that manga so that I can see if I want to read it.
  * There should be a section in the specific’s manga page that displays a list of genres.

# Reviews
## Read
  * As a user, I can navigate to a specific manga page and view its reviews so that I can read reviews for that specific manga.
  * On the specific manga page there should be a reviews section that has a list of reviews. 
  * For each review, there should be a reviewer, the review itself, and a timestamp displayed. 

## Create
  * As a logged in user, I can navigate to a specific manga page and add a review to that manga so that I can express my opinions on the specific manga and let other users read it.
  * On the specific manga page there should be a "Leave a Review Form" button where I can submit my review.
  * Upon submission, the review should be dynamically rendered on the specific manga page displaying my review. 

## Update
  * As a logged in user, I can navigate to a specific manga page and update my review for that page so that I can modify my opinions on the specific manga and let other users read it.
  * On the specific manga page there should be an edit button next to my review.
  * When I click on it, it should dynamically display an edit review form.
  * Upon submission, the updated review should be displayed dynamically on the specific manga page.

## Delete
  * As a logged in user, I can navigate to a specific manga page and delete my review(s) for that page so that I can delete my opinions on the specific manga and so other users cannot read it.
  * On the specific manga page there should be an delete button next to my review.
  * When I click on it, it should dynamically remove my review from the list of reviews on the specific manga page.

# Votes
## Read
  * All users can view the upvotes and downvotes for a specific manga on the manga's details page.

## Create
  * As a logged in user, I can upvote/downvote a specific manga that I like/dislike.
  * On that specific manga's detail page, there should be an upvote and downvote button. 
  * When I click on a upvote or downvote button, the other button should be grayed out so that I cannot click it.

## Update
  * As a logged in user, I can undo my upvote or downvote.
  * When I unclick the vote botton that I originally selected, both upvote and downvote buttons will be highlighted again so that I can change my vote. 