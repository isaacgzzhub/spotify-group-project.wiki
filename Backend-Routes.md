# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users

### User Sign-Up

* A new user can signup to create an account

  * `POST /api/users`

### User Login

* A signed up user can login to their account

  * `POST /api/session`

## Songs

### Get all songs

* Get all songs

  * `GET /api/songs`

### Create a new song

* A logged in user can upload a new song

  * `POST /api/songs`

### Update an existing song

* A logged in user can update their existing song

  * `POST /api/songs/upload-song`

### Delete an existing song

* A logged in user can delete their existing song

  * `DELETE /api/songs/:song-id`

## Albums

### Get all albums

* Get all albums

  * `GET /api/albums`

### Create an album

* A logged in user can create an album

  * `POST /api/albums`

### Update an existing album

* A logged in user can update their existing album

  * `PUT /api/albums/:album-id`

### Delete an existing album

* A logged in user can delete their existing album

  * `DELETE /api/albums/:album-id`

## Likes

### Get all liked songs by current user

* Get all songs liked by the logged in user

  * `GET /api/liked-songs`

### Like a song

* A logged in user can like a song

  * `POST /api/songs/:song-id/like`

### Unlike a song

* A logged in user can unlike a song

  * `DELETE /api/songs/:song-id/like`

## Playlists

### Get all playlists

* A logged in user can get all their playlists

  * `GET /api/playlists`

### Create a playlist

* A logged in user can create their own playlist

  * `POST /api/playlists`

### Delete a playlist

* A logged in user can delete their playlist

  * `DELETE /api/playlists/:playlist-id`