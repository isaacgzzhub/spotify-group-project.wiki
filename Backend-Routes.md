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

## Get all songs

* description

  * `GET /api/songs`

## Upload a new song

* description

  * `POST /api/songs`

## Update an existing song

* description

  * `POST /api/songs/upload-song`

## Delete an existing song

* description

  * `DELETE /api/songs/:song-id`

## Get all albums

* description

  * `GET /api/albums`

## Create an album

* description

  * `POST /api/albums`

## Update an existing album

* description

  * `PUT /api/albums/:album-id`

## Delete an existing album

* description

  * `DELETE /api/albums/:album-id`

## Get all liked songs by current user

* description

  * `GET /api/liked-songs`

## Like a song

* description

  * `POST /api/songs/:song-id/like`

## Unlike a song

* description

  * `DELETE /api/songs/:song-id/like`

## Get all playlists

* description

  * `GET /api/playlists`

## Create a playlist

* description

  * `POST /api/playlists`

## DELETE a playlist

* description

  * `DELETE /api/playlists/:playlist-id`