Component Hierarchy with Wireframes.
Functional Component Hierarchy
* Root
  - App
    - NavBar
    - MainPage
    - Footer
# NavBar
* NavBar
  - Components:
    - SessionButtonsContainer + SessionButtons
      - State: session
Note: All other components are rendered inside of MainPage
[[https://github.com/clustermass/cookhouse_stories/blob/master/wiki/wireframes_img/image1.png|alt=1]]
#Recipies index page 
* RecipeIndexContainer + RecipeIndex 
  - Route: /#/
  - State: recipes , users, comments, images, comments, session
   - Components:
     - RecipeIndexContainer 
       - RecipeIndex

[[https://github.com/clustermass/cookhouse_stories/blob/master/wiki/wireframes_img/image4.png|alt=1]]

# Recipie page 
* RecipeIndexContainer + RecipeIndex + RecipeIndexItem
  - Route: /#/recipe/recipeId
  - State: recipes , users, comments, images, comments, session, ingredients
  - Components:
    - RecipeShowItemContainer
      - RecipeShowItem

[[https://github.com/clustermass/cookhouse_stories/blob/master/wiki/wireframes_img/image6.png|alt=1]]

# Add New Recipie page 
* AddRecipeContainer + AddRecipe
  - Route: /#/recipe/new
  - State: recipes , users, comments, images, comments, session, ingredients
  - Components:
    - AddRecipeContainer 
      - AddRecipe




[[https://github.com/clustermass/cookhouse_stories/blob/master/wiki/wireframes_img/image2.png|alt=1]]

# Search page 
* SearchIndexContainer+ SearchIndex + SearchRecipeIndexItemContainer + SearchRecipeIndexItem
  - Route: /#/search
  - State: recipes , users, comments, images, comments, session, ingredients
  - Components:
    - SearchIndexContainer
      - SearchIndex 
         - SearchRecipeItem

[[https://github.com/clustermass/cookhouse_stories/blob/master/wiki/wireframes_img/image3.png|alt=1]]

# Profile page 
* ProfileContainer + ProfileIndexPage + RecipeIndexContainer (reused) + RecipeIndex(reused)
  - Route: /#/user/userId
  - State: recipes , users, comments, images, comments, session, ingredients
  - Components:
    - ProfileContainer 
      - ProfileIndexPage 
        - RecipeIndexContainer 
          - RecipeIndex

[[https://github.com/clustermass/cookhouse_stories/blob/master/wiki/wireframes_img/image5.png|alt=1]]




