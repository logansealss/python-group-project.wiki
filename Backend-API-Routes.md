# Backend API Routes

## Tasks

| Feature                    | Route                          |
| -----------                | -----------                    |
| Create a task              | ```POST /api/tasks```          |
| Get all tasks for a user   | ```GET /api/tasks```           |
| Get a task by id           | ```GET /api/tasks/:id```       |
| Delete a task by id        | ```DELETE /api/tasks/:id```    |
| Update a task by id        | ```PUT /api/tasks/:id```       |
| Add a tag to a task by id  | ```POST /api/tasks/:taskId/tags/tagId``` |
| Remove a tag from a task by id  | ```DELETE /api/tasks/:taskId/tags/:tagId``` |

## Lists

| Feature                    | Route                          |
| -----------                | -----------                    |
| Create a list              | ```POST /api/lists```          |
| Get all lists for a user   | ```GET /api/lists```           |
| Get a list by id           | ```GET /api/lists/:id```       |
| Delete a list by id        | ```DELETE /api/lists/:id```    |
| Update a list by id        | ```PUT /api/lists/:id```       |

## Tags

| Feature                    | Route                          |
| -----------                | -----------                    |
| Create a tag               | ```POST /api/tags```           |
| Get all tags for a user    | ```GET /api/tags```            |
| Get a tag by id            | ```GET /api/tags/:id```        |
| Delete a tag by id         | ```DELETE /api/tags/:id```     |
| Update a tag by id         | ```PUT /api/tags/:id```        |
