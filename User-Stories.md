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

# Mangas
## Read
  * As a user, we can navigate to the Manga's page that displays top Manga's
    * So that I can browse the manga collection on the site
### Acceptance Criteria:
  * There should be a nav link to the /mangas page
  * There should be a clear display of mangas title with respective img files
  * Each manga should include a link to that manga's single resource page (/mangas/:id)