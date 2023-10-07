# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
* After a successful log in, I'd like to go to the landing page, which will consist of: a list of albums, songs, recently played, and liked songs.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * Users that are not logged in shouldn't be able to interact with the webpage. 
    * I can log out of my account and be redirected to a page displaying the signup / login form.
      * So that I can easily log out to keep my information secure.

## Songs

### Get Songs

* As a logged in user, I want to be able to view all songs ordered by most recently added
  * When I'm on the /songs page:
    * I want to see my ten most recently added songs, so that I can easily listen to these songs
    * I want to see a button that lets me add it to a album like a dropdown.
    * I want to see a button that lets me edit the song.
    * I want to see a button that lets me delete the song.

### Upload Song

* As a logged in user, I want to be able to upload a new song
  * When I'm on the /songs page, there will be a button showing "upload song":
    * When we click it, go to a different page (/songs/create) and display a form that allows the user to give the song a title, artist, an url 
      field to upload an MP3, etc. 
    * Once I click "submit form", on a successful submission, I should be redirected back to the /songs page, and see the newly uploaded song appear in 
      the top left corner of the page since it's ordered by most recently added
      * Otherwise, I want to display errors at the top of the form if the user submits the form with errors.

### Update an existing song

* As a logged in user, I want to be able to edit my own existing song
  * When I'm on the /songs page, I want to be able to click the "update" button under the song to edit the song
  * When the edit the song button is clicked, we get redirected to a different page (/songs/edit) which displays the same form as the upload song form, 
    but with the song details filled in already.  
  * Once I click "submit form", on a successful submission, I should be redirected back to the /songs page, and see the newly edited song appear in 
    the top left corner of the page since it's ordered by most recently added / edited
    * Otherwise, I want to display errors at the top of the form if the user submits the form with errors.

### Delete a song

* As a logged in user, I want to be able to delete my own existing song
  * When I'm on the /songs page, I want to be able to click the "delete" button under the song to delete the song
  * When the delete the song button is clicked, a modal pops up to confirm the action.  
  * Once I click "Delete", on a successful submission, I shouldn't see the song on the list.
  * If I click "Cancel" everything stays the same.
    * Otherwise, I want to display errors at the top of the modal if the user submits the action with errors.
    * If I click outside the modal the modal closes up and nothing happens.

## Albums

### Get Albums

* As a logged in user, I want to be able to view all albums ordered by most recently added
  * When I'm on the /albums page:
    * I want to see my ten most recently added albums, so that I can easily listen to these songs in the albums.
    * If I click on the album I want to be able to see all the songs that are part of the album.

### Create Album

* As a logged in user, I want to be able to create a new album
  * When I'm on the /albums page, there will be a button showing "create album":
    * When we click it, go to a different page (/albums/create) and display a form that allows the user to give the album a title, artist and image's 
      url.
    * Once I click "submit form", on a successful submission, I should be redirected back to the /albums page, and see the newly created album appear in 
      the top left corner of the page since it's ordered by most recently added
      * Otherwise, I want to display errors at the top of the form if the user submits the form with errors.

### Update an existing album

* As a logged in user, I want to be able to edit my own existing album
  * When I'm on the /albums page, I want to be able to click the "update" button under the album to edit the album
  * When the edit the album button is clicked, we get redirected to a different page (/albums/edit) which displays the same form as the upload album 
    form, but with the album details filled in already.  
  * Once I click "submit form", on a successful submission, I should be redirected back to the /albums page, and see the newly edited album appear in 
    the top left corner of the page since it's ordered by most recently added / edited
    * Otherwise, I want to display errors at the top of the form if the user submits the form with errors.

### Delete an album

* As a logged in user, I want to be able to delete my own existing album
  * When I'm on the /albums page, I want to be able to click the "delete" button under the album to delete the album and the songs from the album.
  * When the delete the album button is clicked, a modal pops up to confirm the action.  
  * Once I click "Delete", on a successful submission, I shouldn't see the album nor the songs on the lists.
  * If I click "Cancel" everything stays the same.
    * Otherwise, I want to display errors at the top of the modal if the user submits the action with errors.
    * If I click outside the modal the modal closes up and nothing happens.