# API - Routes
The API routes in this app are used to fetch the information that will be used by the front-end with the react framework and also vice versa. 

# Photos
* A log in user can upload pictures to their account.
  * POST /api/photos
* A log in user can get all their photos.
  * GET /api/photos/private
* A log in user can get a specific photo.
  * GET /api/photos/:id
* A log in user can delete their pictures.
  * DELETE /api/photos/:id
* A log in user can update the information of their pictures.
  * PATCH /api/photos/:id


# Albums 
* A log in user can create an album
  * POST /api/albums
* A log in user can add photos to their albums.
  * GET /api/albums/:id
* A log in user can delete an album 
  * DELETE /api/albums/:id
* A log in user can update their albums
  * PATCH /api/albums/:id

# Comment 
* A log in in user can comment on an album or photo
  * POST /api/comments
* A log in user can delete their comment
  * DELETE /api/comments/:id
* A log in user can update their comment
  * PATCH /api/comments/:id

# Star
* A log in user can start(like) a photo or album
  * POST /api/stars

