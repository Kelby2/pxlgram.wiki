## Users
  - "GET" /api/users { returns user information }
  - "POST" /api/users { sign up user }
  - "PATCH" /api/users { edit user information }

## Session
  - "POST" /api/sessions { sign in user }
  - "DELETE" /api/sessions { sign out user }

## Photos
  - "GET" /api/photos { returns all photos }
  - "GET" /api/photos/:id { returns photo information }
  - "POST" /api/photos/:id { adds new photo post }
  - "DELETE" /api/photos/:id { deletes photo }

## Likes
  - "POST" /api/photos/:photoId/likes { creates like for photo by current_user }
  - "DELETE" /api/photos/:photoId/likes { removes like for photo by current_user }

## Follows
  - "POST" /api/users/:userId/follows { creates follow for photo by current_user }
  - "DELETE" /api/users/:userId/follows { removes follow for photo by current_user }

## Comments
  - "POST" /api/users/:userId/comments { creates comments for photo by current_user }
  - "DELETE" /api/users/:userId/comments { removes comment for photo by current_user }

## Frontend
* / { for login/sign-up }
* / { landing page if logged_in }
* /users/:userId { user profile show page }
* /users/:userId/edit { edit user info }
