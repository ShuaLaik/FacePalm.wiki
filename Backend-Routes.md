# HTML Endpoints
  
- `GET` `\` `staticpages#root`

# API endpoints

## `Users`
- `GET` `/api/user/:id` - Pulls up a `User` page
- `POST` `/api/user` - Creates a new `User`
- `PATCH` `/api/user/:id` - Edits a `User`'s account
- `DESTROY` `/api/user/:id` - Deletes an existing user

## `Posts`
- `GET` `/users/:id/posts` - Find all of a specific user's `Posts`
- `POST` `users/:id/posts` - Create a new post for a specific `User`
- `PATCH` `/posts/:id` - Edit an existing `Post`
- `DESTROY` `/posts/:id` - Delete a `Post`

## `Images`
- `POST` `/images` - Add an `Image` link to database
- `DESTROY` `/images/:id` - Delete an `Image` link from database

## `Notifications`
- `POST` `/users/:id/notifications` - Create a new `Notification` for a specific `User`
- `DESTROY` `/notifications/:id` - Destroy a `Notification` when clicked


## `Acquaintances` 
- `POST` `/users/:id/acquaintances` - Create a new `Acquaintance` relation 
- `DESTROY` `/acquaintances/:id` - Delete an `Acquaintance` relation