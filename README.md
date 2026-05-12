#  Task Manager REST API (Laravel)

A simple and clean RESTful API built with **Laravel** for managing tasks.  
This project demonstrates full **CRUD operations**, proper HTTP status codes, and JSON-based communication.

---

##  Features

- Create a new task
- Retrieve all tasks
- Retrieve a single task by ID
- Update existing tasks
- Delete tasks
- JSON responses
- RESTful API design

---

##  Tech Stack

- PHP 8+
- Laravel 11
- MySQL / SQLite
- Postman (for API testing)

---

##  Database Structure

**tasks table**

| Field         | Type      | Description                    |
|--------------|----------|--------------------------------|
| id           | bigint   | Primary key                    |
| title        | string   | Task title                     |
| description | text     | Task description               |
| is_completed | boolean  | Task completion status         |
| created_at  | datetime | Created timestamp              |
| updated_at  | datetime | Updated timestamp              |

---

## 🔌 API Endpoints

### Get all tasks

GET /api/tasks

---

### Get a single task

GET /api/tasks/{id}

---

### Create a task

POST /api/tasks


**Request Body**
```json
{
  "title": "Learn Laravel REST API",
  "description": "Practice building APIs with Laravel"
}

Response

201 Created

---

### Update a task

PUT /api/tasks/{id}

Request Body

{
  "title": "Learn Laravel API",
  "description": "Practice CRUD operations",
  "is_completed": true
}

---

### Delete a task

DELETE /api/tasks/{id}

Response

"Task deleted successfully!"

---

 Screenshots

API tested using Postman

task-manager-api\screenshots

show-task.png

create-task.png

update-task.png

delete-task.png

---

 Project Status
 CRUD API completed

 Tested with Postman

---

 Possible Improvements
Request validation
API Resources
Pagination
Authentication using Laravel Sanctum
Frontend integration (React / Vue)

