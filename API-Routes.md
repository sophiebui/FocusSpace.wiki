## Splash
This route renders the landing page of the app.
GET /

## Auth/Users
Users can login, signup or log in as a demo user.
* `GET /signup`
* `POST /signup`
* `GET /login`
* `POST /login`

## Places
Authenticated users can view, create, edit, and delete a place.
* `GET /api/places`
* `GET /api/places/:placeId`
* `POST /api/places`
* `PUT /api/places/:placeId`
* `DELETE /api/places/:placeId`
