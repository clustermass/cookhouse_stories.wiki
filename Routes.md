# Routes
**HTML**
- GET / StaticPagesController#root
* **API Endpoints**<br>
    - _users_
       - GET /api/users - returns the user information
       - POST /api/users - sign up
    - _session_
       - POST /api/session - log in
       - DELETE /api/session - log out
    - _recipes_
       - GET /api/ - returns all recipes 
       - GET /api/recipes/:recId - returns recipe
       - GET /api/recipes/new - returns new recipe form
       - GET /api/recipes/:recId/edit - returns recipe edit form
       - POST /api/recipe - creates a recipe
       - PATCH /api/recipes/:recId - updates a recipe
       - DELETE /api/recipes/:recId - remove a recipe
     - _comments_
       - POST /api/recipes/:recId/add - add comment to recipe



* **Frontend Routes**
    - / - index page, displays all available recipes
    - /login - login page let user log in
    - /signup - sign-up page let user sign up
    - /users/:userId - user profile
    - /recipes/new - form to create a recipe
    - /recipes/:recId - shows current recipe
    - /recipes/:recId/edit - form to edit recipe
