# IdeaFlow API Server

Mock REST API server for IdeaFlow using JSON Server.

## Installation

```bash
cd server
npm install
```

## Running the Server

```bash
npm start
```

The server will start on `http://localhost:3001`

## Environment Variables

You can configure the server port using environment variables:

```bash
PORT=3001 npm start
```

## Deployment

This server can be deployed to any Node.js hosting platform:

### Heroku
```bash
heroku create ideaflow-api
git subtree push --prefix server heroku main
```

### Railway
1. Create a new project
2. Connect your GitHub repository
3. Set root directory to `/server`
4. Railway will auto-detect and deploy

### Render
1. Create a new Web Service
2. Build Command: `npm install`
3. Start Command: `npm start`
4. Set root directory to `server`

### Vercel
Add `vercel.json` in the server folder:
```json
{
  "version": 2,
  "builds": [
    {
      "src": "server.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "server.js"
    }
  ]
}
```

## API Endpoints

- `GET /ideas` - Get all ideas
- `POST /ideas` - Create new idea
- `GET /ideas/:id` - Get idea by ID
- `PATCH /ideas/:id` - Update idea
- `DELETE /ideas/:id` - Delete idea
- `GET /users` - Get all users
- `GET /topics` - Get all topics
- `GET /comments` - Get comments
- `POST /comments` - Create comment
- `GET /notifications` - Get notifications
- `POST /notifications` - Create notification
- `PATCH /notifications/:id` - Update notification

## Database

The database is stored in `db.json`. This file contains all the mock data for:
- Users
- Ideas
- Topics
- Comments
- Notifications
- Invitations

## CORS

CORS is enabled for all origins. Update `server.js` if you need to restrict origins in production.
