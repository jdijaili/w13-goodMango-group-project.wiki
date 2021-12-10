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


# Mangas
## Read
  * As a user, we can navigate to the Manga's page that displays top Manga's
    * So that I can browse the manga collection on the site
### Acceptance Criteria:
  * There should be a nav link to the /mangas page
  * There should be a clear display of mangas title with respective img files
  * Each manga should include a link to that manga's single resource page (/mangas/:id)