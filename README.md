# Humanize_backend

A basic Node.js application with Express.js framework following a structured folder organization.

## Folder Structure

```
.
├── app.js                  # Main application entry point
├── controllers/            # Controller functions
│   └── homeController.js   # Home route controller
├── middleware/             # Custom middleware
│   └── logger.js           # Logger middleware
├── routes/                 # Route definitions organized by feature
│   └── home/               # Home feature routes
│       └── homeRoutes.js   # Home routes
└── package.json            # Project dependencies and scripts
```

## Installation

```bash
npm install
```

## Running the Application

```bash
npm start
```

The server will start on port 3000 (or the port specified in the PORT environment variable).

## Features

- **GET /** - Returns "hello world"

## Architecture

- **Routes**: Organized by feature in the `routes/` directory
- **Controllers**: Business logic separated into controller files in the `controllers/` directory
- **Middleware**: Custom middleware functions in the `middleware/` directory
