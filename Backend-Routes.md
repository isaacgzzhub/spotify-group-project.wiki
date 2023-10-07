# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User Sign-Up

* description

  * `POST /api/users`

## User Login

* description

  * `POST /api/session`

## Home

* description

  * `GET /api/`


## Get all liked songs by current user

* description

  * `GET /api/session/liked-songs`

## Get all liked albums by current user

* description

  * `GET /api/session/liked-albums`

## Get all songs

* description

  * `GET /api/songs`

## Upload a new song

* description

  * `POST /api/songs/upload-song`

## Update an existing song

* description

  * `POST /api/songs/upload-song`

## FauxLikes

* A logged in user can FauxLike or FauxUnlike a FauxTweet or FauxComment with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/fauxtweets/:id/likes`
  * `POST /api/fauxcomments/:id/likes`
  * `DELETE /api/fauxtweets/:id/likes`
  * `DELETE /api/fauxcomments/:id/likes`