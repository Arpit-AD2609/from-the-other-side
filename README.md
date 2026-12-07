# 👻 From the Other Side

A full-stack web application that allows users to share, discover and explore paranormal sightings and mysterious encounters.

The application is built using native Node.js and vanilla JavaScript, focusing on core backend development concepts without relying on frameworks such as Express.js.

## Features

- Browse previously submitted paranormal sightings.
- Submit new sightings with titles, descriptions, locations, dates and times.
- Dynamically render expandable story cards.
- Retrieve and submit data through REST API endpoints.
- Store and retrieve sightings using persistent JSON file storage.
- Sanitize user-submitted string inputs.
- Serve static files using a custom Node.js HTTP server.
- Handle content types, HTTP status codes and custom 404 pages.
- Validate form inputs and display submission feedback.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and layout |
| JavaScript (ES6+) | Frontend functionality |
| Node.js | Backend development |
| Node.js HTTP Module | Custom HTTP server |
| Node.js File System | Reading and writing data |
| Fetch API | Client-server communication |
| JSON | Persistent data storage |
| sanitize-html | Input sanitization |

## Project Structure

```
from-the-other-side/
├── data/
│   └── data.json
├── handlers/
│   └── routeHandlers.js
├── public/
│   ├── images/
│   ├── index.html
│   ├── index.css
│   ├── index.js
│   ├── sightings.html
│   ├── upload-sighting.html
│   ├── upload-sighting.js
│   └── 404.html
├── utils/
│   ├── addNewSighting.js
│   ├── getContentType.js
│   ├── getData.js
│   ├── parseJSONBody.js
│   ├── sanitizeInput.js
│   ├── sendResponse.js
│   └── serveStatic.js
├── package.json
├── package-lock.json
└── server.js
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api` | Retrieve all paranormal sightings |
| POST | `/api` | Submit a new paranormal sighting |

### Example POST Request Body

```json
{
  "title": "A Mysterious Encounter",
  "location": "Pune, India",
  "timeStamp": "7 December 2026, 22:30",
  "text": "An unusual experience on a quiet evening."
}
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Arpit-AD2609/from-the-other-side.git
```

### 2. Navigate to the project directory

```bash
cd from-the-other-side
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the server

```bash
npm start
```

### 5. Open the application

Visit the following URL in your browser:

```
http://localhost:8000
```

## Concepts Practiced

- Native Node.js HTTP server development
- HTTP request and response lifecycle
- REST API development
- GET and POST request handling
- Asynchronous JavaScript and Promises
- File system operations
- JSON parsing and serialization
- Static file serving
- MIME types and HTTP headers
- Input sanitization
- Error handling
- Modular backend architecture
- DOM manipulation and event handling
- Client-server communication

## Future Improvements

- Database integration using PostgreSQL
- User authentication and authorization
- Search and filtering functionality
- Image uploads for sightings
- Editing and deleting submitted stories
- Improved server-side validation and security
- Automated API testing
- Cloud deployment

## Project Objective

This project was developed as a hands-on exercise to strengthen the understanding of Node.js, backend fundamentals and full-stack web development without relying on external backend frameworks.

## Attribution

Original project materials credited to Tom Chant in the package metadata.
