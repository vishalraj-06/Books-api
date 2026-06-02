# Books REST API

A simple REST API built with Node.js and Express to perform CRUD operations on a list of books stored in memory.

## Features

* Get all books
* Add a new book
* Update an existing book
* Delete a book

## Technologies Used

* Node.js
* Express.js
* Postman (for testing)

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project folder:

```bash
cd books-api
```

3. Install dependencies:

```bash
npm install
```

## Run the Application

```bash
node server.js
```

The server will start on:

```text
http://localhost:3000
```

## API Endpoints

### Get All Books

```http
GET /books
```

### Add a Book

```http
POST /books
```

Request Body:

```json
{
  "title": "Book Title",
  "author": "Author Name"
}
```

### Update a Book

```http
PUT /books/:id
```

### Delete a Book

```http
DELETE /books/:id
```

## Notes

* Data is stored in memory and will be reset when the server restarts.
* No database is used in this project.
