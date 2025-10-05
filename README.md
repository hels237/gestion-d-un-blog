
# Blog API Documentation

## Repository
**Git Repository**: https://github.com/hels237/gestion-d-un-blog.git

## Overview
This API provides endpoints for managing blog articles and comments. Users can create, retrieve, update, and delete articles, as well as add comments to articles.

## Base URL
```
http://localhost:8080
```

---

## Endpoints

### 1. Retrieve All Articles
**GET** `/api/articles`

#### Description
Fetches a list of all articles, including comments.

#### Response Example
```json
{
    "content": [
        {
            "articleId": 1,
            "title": "Introduction to HTML5",
            "content": "HTML5 is the latest version...",
            "publicationDate": "2025-04-03T15:08:33.492405",
            "lastUpdated": "2025-04-03T15:08:33.491407",
            "comments": [
                { "createdAt": "2025-04-03T16:20:06.330759", "text": "Great article!" }
            ]
        }
    ]
}
```

### 2. Retrieve an Article by ID
**GET** `/api/articles/{articleId}`

#### Description
Fetches a single article by its ID.

#### Response Example
```json
{
    "articleId": 1,
    "title": "Introduction to HTML5",
    "content": "HTML5 is the latest version...",
    "publicationDate": "2025-04-03T15:08:33.492405",
    "lastUpdated": "2025-04-03T15:08:33.491407"
}
```

### 3. Create an Article
**POST** `/api/articles`

#### Description
Creates a new blog article.

#### Request Body Example
```json
{
    "title": "The Impact of Climate Change",
    "content": "Rising temperatures and extreme weather events..."
}
```

#### Response Example
```json
{
    "articleId": 3,
    "title": "The Impact of Climate Change",
    "content": "Rising temperatures and extreme weather events...",
    "publicationDate": "2025-04-03T15:08:33.492405",
    "lastUpdated": "2025-04-03T15:08:33.491407"
}
```

### 4. Update an Article
**PATCH** `/api/articles/{articleId}`

#### Description
Updates an existing article.

#### Request Body Example
```json
{
    "title": "Updated Title",
    "content": "Updated content."
}
```

#### Response Example
```json
{
    "articleId": 3,
    "title": "Updated Title",
    "content": "Updated content."
}
```

### 5. Delete an Article
**DELETE** `/api/articles/{articleId}`

#### Description
Deletes an article by ID.

#### Response
- **204 No Content** (if deleted successfully)
- **404 Not Found** (if the article does not exist)

### 6. Add a Comment to an Article
**POST** `/api/articles/{articleId}/comments`

#### Description
Adds a comment to an article.

#### Request Body Example
```json
{
    "text": "Great article! Very informative."
}
```

#### Response Example
```json
{
    "commentId": 1,
    "text": "Great article! Very informative.",
    "createdAt": "2025-04-03T16:20:06.330759"
}
```

---

## Error Handling

### Example Error Response
```json
{
    "code": "NOT_FOUND",
    "message": "No article found with ID 10"
}
```

- **400 Bad Request**: Validation errors (e.g., missing required fields)
- **404 Not Found**: Requested resource does not exist
- **500 Internal Server Error**: Unexpected errors

---

## How to Run the API
1. Ensure you have Java 17+ and PostgreSQL installed.
2. Clone the project repository:
   ```bash
   git clone https://github.com/hels237/gestion-d-un-blog.git
   ```
3. Configure PostgreSQL database `blogdb` on port 5432.
4. Start the application:
   ```bash
   ./mvnw spring-boot:run
   ```
5. Access Swagger UI: http://localhost:8080/swagger-ui.html
6. Use Postman or Swagger to test the endpoints.




