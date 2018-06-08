# Routes
**HTML**
- GET / StaticPagesController#root
* **API Endpoints**<br>
    - _users_
       - GET `/api/users` - returns the user information
       - POST `/api/users` - sign up
    - _session_
       - POST `/api/session` - log in
       - DELETE `/api/session` - log out
    - _recipes_
       - GET `/api/` - returns main page with all recipes 
       - GET `/api/recipes/:id` - returns recipe
       - GET `/api/recipes/new` - returns new recipe form
       - GET `/api/recipes/:id/edit` - returns recipe edit form
       - POST `/api/recipe` - creates a recipe
       - PATCH `/api/recipes/:id` - updates a recipe
       - DELETE `/api/recipes/:id` - remove a recipe
     - _comments_
       - POST `/api/recipes/:id/add` - add comment to recipe
       - GET `/api/comments - gets` comment(s) from server


* **Frontend Routes**
    - `/` - index page, displays all available recipes
    - `/login` - login page let user log in
    - `/signup` - sign-up page let user sign up
    - `/users/:userId` - user profile
    - `/recipes/new` - form to create a recipe
    - `/recipes/:recId` - shows current recipe
    - `/recipes/:recId/edit` - form to edit recipe
