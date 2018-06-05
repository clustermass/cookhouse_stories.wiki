| Users                                     |         |                                                                                                                                |
|-------------------------------------------|---------|--------------------------------------------------------------------------------------------------------------------------------|
| id                                        | integer | not null; primary key                                                                                                          |
| username                                  | string  | not null; indexed; unique                                                                                                      |
| password_digest                           | string  | not null                                                                                                                       |
| session_token                             | string  | not null; indexed; unique                                                                                                      |
| Recipes                                   |         |                                                                                                                                |
| id                                        | integer | not null; primary key                                                                                                          |
| author_id                                 | integer | Not null                                                                                                                       |
| title                                     | string  | Not null                                                                                                                       |
| main_picture_url                          | string  | Not null                                                                                                                       |
| cooking_time                              | integer | Not null; (minutes)                                                                                                            |
| difficulty_id                             | integer | not null; foreign key (references difficulty)                                                                                  |
| cuisine_id                                | integer | not null; foreign key (references cuisine)                                                                                     |
| category_id                               | integer | not null; foreign key (references category)                                                                                    |
| main_ingridient                           | integer | not null; foreign key (references ingredients)                                                                                 |
| diet_id                                   | integer | not null; foreign key (references diet)                                                                                        |
| step_id                                   | integer | not null; foreign key (references step)                                                                                        |
| Videos                                    |         |                                                                                                                                |
| id                                        | integer | not null; primary key                                                                                                          |
| author_id                                 | integer | Not null                                                                                                                       |
| title                                     | string  |                                                                                                                                |
| video_url                                 | string  | Not null                                                                                                                       |
| Users to Recipes join table for favorites |         |                                                                                                                                |
| user_id                                   | integer | not null; foreign key (references users);  indexed; part of a unique combination user_id with recipe_id                        |
| recipe_id                                 | integer | not null; foreign key (references recipes);  indexed; part of a unique combination user_id with user_id                        |
| Ingredients                               |         |                                                                                                                                |
| id                                        | integer | not null; primary key                                                                                                          |
| name                                      | string  | Not null; unique                                                                                                               |
| Difficulty                                |         |                                                                                                                                |
| id                                        | integer | not null; primary key                                                                                                          |
| difficulty                                | string  | Not null; unique                                                                                                               |
| Ingredients join table                    |         |                                                                                                                                |
| recepie_id                                | integer | not null; foreign key (references recipes);  indexed; part of a unique combination recepie_id with ingridient_id               |
| ingridient_id                             | integer | not null; foreign key (references ingredient);  indexed; part of a unique combination recepie_id with ingridient_id            |
| ingridient_amount                         | integer | Not null                                                                                                                       |
| ingridient_measuring                      | string  | not null; foreign key,(references ingridient_measuring);  indexed;  part of a unique combination ingridient_id with recepie_id |
| Comments                                  |         |                                                                                                                                |
| id                                        | integer | Not null                                                                                                                       |
| user_id                                   | integer | not null; foreign key (references comment author - user_id)                                                                    |
| recepie_id                                | integer | not null; foreign key (references recipe)                                                                                      |
| body                                      | text    | Not null                                                                                                                       |
| Steps                                     |         |                                                                                                                                |
| id                                        | integer | Not null; primary key                                                                                                          |
| video_id                                  | integer | not null; foreign key (references video)                                                                                       |
| body                                      | text    | Not null                                                                                                                       |
| Category                                  |         |                                                                                                                                |
| id                                        | integer | Not null; primary key                                                                                                          |
| category                                  | string  | Not null; unique                                                                                                               |
| Diet                                      |         |                                                                                                                                |
| id                                        | integer | Not null; primary key                                                                                                          |
| diet                                      | string  | Not null; unique                                                                                                               |
| Cuisine                                   |         |                                                                                                                                |
| id                                        | integer | Not null; primary key                                                                                                          |
| cuisine                                   | string  | Not null                                                                                                                       |
| Ingredients Measuring                     |         |                                                                                                                                |
| id                                        | integer | Not null; primary key                                                                                                          |
| ingredient                                | string  | Not null; unique                                                                                                               |
|                                           |         |                                                                                                                                |