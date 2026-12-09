# Task Management System API

A beginner-friendly REST API built with Node.js, Express.js, MongoDB and Mongoose. It supports task CRUD, validation, search, filters, sorting and summary statistics.

## Features
- Create, view, update and delete tasks
- Default status `Pending` and priority `Medium`
- Filter by status and priority
- Case-insensitive title search
- Sort by latest, oldest or due date
- Task summary counts
- Mongoose schema validation and centralized error handling
- Environment-based configuration

## Tech stack
Node.js, Express.js, MongoDB, Mongoose, dotenv, Nodemon and Postman.

## Requirements
Install Node.js (LTS) and either MongoDB Community Server or a MongoDB Atlas database.

## Setup
1. Extract the project and open this folder in VS Code.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Copy `.env.example` to a new file named `.env`.
4. Set `MONGODB_URI` to your local MongoDB URI or MongoDB Atlas connection string.
5. Start in development mode:
   ```bash
   npm run dev
   ```
   Or run with `npm start`.
6. Open `http://localhost:5000/`. You should receive a JSON status response.

Never commit `.env`. The `.gitignore` file excludes it and `node_modules`.

## Environment variables
| Variable | Description | Example |
|---|---|---|
| PORT | Server port | `5000` |
| MONGODB_URI | MongoDB connection string | `mongodb://127.0.0.1:27017/task_management` |
| NODE_ENV | Runtime environment | `development` |

## API endpoints
Base URL: `http://localhost:5000`

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Check server |
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/stats` | Get task counts |
| GET | `/api/tasks/:id` | Get one task |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

### Query parameters
- `status=Pending`, `status=In Progress`, or `status=Completed`
- `priority=Low`, `priority=Medium`, or `priority=High`
- `search=assignment` searches task titles
- `sort=latest`, `sort=oldest`, or `sort=dueDate`

Parameters can be combined, for example:
`GET /api/tasks?status=Pending&priority=High&search=assignment&sort=latest`

### Example create request
`POST /api/tasks` with JSON body:
```json
{
  "title": "Complete Node.js Assignment",
  "description": "Build a REST API using Express",
  "priority": "High",
  "status": "Pending",
  "dueDate": "2026-12-10"
}
```

### Example update request
`PATCH /api/tasks/TASK_ID`:
```json
{
  "status": "In Progress",
  "priority": "High"
}
```

## Response and error handling
Successful creation returns `201`; successful reads, updates and deletes return `200`. Invalid input or IDs return `400`, missing resources/routes return `404`, and unexpected server errors return `500`. Responses use JSON.

## Postman testing
Import `postman/Task-Management-API.postman_collection.json` into Postman. Select the collection's `baseUrl` variable (default `http://localhost:5000`). Run the requests in order. Create a task first, copy its `_id` into the `taskId` collection variable, then test read, update and delete. Also test invalid IDs, invalid enum values and missing task IDs.

## Git and GitHub
Create a public GitHub repository and push this project. Make at least 12 meaningful commits as you build and test it; do not create misleading or backdated commits. Example progression:
1. Add project package and scripts
2. Add environment example and gitignore
3. Add MongoDB connection
4. Add task schema and model
5. Add Express server
6. Add task routes
7. Add create task controller
8. Add get tasks controller
9. Add update and delete controllers
10. Add filters, search and sorting
11. Add statistics endpoint
12. Add error middleware and documentation
13. Add Postman collection and final tests

## Deployment
For deployment, create a MongoDB Atlas database, configure the hosting provider's environment variables (`MONGODB_URI`, `PORT` if required, and `NODE_ENV=production`), connect your GitHub repository to Render/Railway or another Node.js host, and deploy. Add your final live API URL to this README after deployment. Do not publish database credentials.

**Live API URL:** Add your deployed URL here after deployment.

## AI usage note
AI assistance was used to help draft the starter code, project structure, documentation and Postman collection. Review, run, test and understand every file, and adapt the work yourself before submission. Explain the code in your own words during the viva.
