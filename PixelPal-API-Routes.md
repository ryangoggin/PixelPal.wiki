# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Server

* A logged in user may create one of their own Server
  * `POST /api/server/:id`


## Channel

## Messages


## Emoji

* A logged in user can react or remove a reaction with an Emoji without causing a refresh/redirect.
  
  * `POST /api/~add input~/`
  * `POST /api/~add input~/`
  * `DELETE /api/~add input~/`
  * `DELETE /api/~add input~/`