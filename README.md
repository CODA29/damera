# Damera Creatives – Full-Stack Blog Platform

Damera Creatives is a full-stack web application that allows users to register, authenticate, create, and publish blog posts. The platform combines a Node.js and Express.js backend with a MongoDB database to manage user accounts and dynamically store and retrieve blog content.

## Live Demo

**[Visit Damera Creatives](https://damera.onrender.com/)**

> **Note:** The application is hosted on Render's free-tier service. Initial loading may take a few moments if the application has been inactive.

## Project Overview

The purpose of this project was to develop a functional full-stack blogging platform while gaining practical experience with server-side development, database integration, user authentication, and RESTful API architecture.

The application follows a client-server architecture in which the frontend communicates with the Express.js backend to process user requests, authenticate users, and manage blog content. MongoDB provides persistent data storage for application information.

## Technologies Used

### Frontend
- **HTML5** – Structures the application's pages and content.
- **CSS3** – Provides styling, layouts, and responsive design.
- **JavaScript (ES6+)** – Handles client-side interactions and dynamic functionality.

### Backend
- **Node.js** – JavaScript runtime environment for server-side development.
- **Express.js** – Backend framework used to build server routes and handle HTTP requests.

### Database
- **MongoDB** – NoSQL database used to store user information and blog posts.

### Development & Deployment
- **Git & GitHub** – Version control and source code management.
- **Render** – Application hosting and deployment.

## Key Features

- **User Registration:** Allows new users to create accounts.
- **User Authentication:** Supports user login and logout functionality.
- **Protected User Access:** Provides authenticated access to blog publishing functionality.
- **Blog Post Creation:** Allows authenticated users to create and publish blog posts.
- **Dynamic Content Rendering:** Retrieves and displays blog posts dynamically.
- **Database Integration:** Uses MongoDB to persist user accounts and published content.
- **RESTful Architecture:** Organizes backend communication through HTTP routes and requests.
- **Responsive Design:** Provides a user interface designed to work across different screen sizes.

## Application Architecture

The application is organized into separate components to maintain a clear distinction between request handling, data management, and presentation.

```text
damera/
│
├── controllers/          # Request handling and application logic
│
├── models/               # Database models and data structures
│
├── public/               # Static frontend assets
│
├── views/                # Application views and templates
│
├── index.js              # Main application entry point
│
├── package.json          # Project dependencies and scripts
│
├── package-lock.json     # Dependency version management
│
├── Procfile              # Deployment process configuration
│
└── README.md             # Project documentation
```

## How It Works

The application follows a straightforward user workflow:

1. **Registration:** New users create an account through the registration interface.
2. **Authentication:** Registered users log in to access authenticated functionality.
3. **Content Creation:** Authenticated users can compose and publish blog posts.
4. **Data Persistence:** Blog posts are stored in MongoDB for persistent access.
5. **Dynamic Display:** The application retrieves and renders published posts for visitors.
6. **Logout:** Authenticated users can log out of their accounts.

## Getting Started

Follow the instructions below to run the project locally.

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [MongoDB](https://www.mongodb.com/) account or local MongoDB installation
- [Git](https://git-scm.com/)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/CODA29/damera.git
```

**2. Navigate to the project directory**

```bash
cd damera
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env` file in the root directory and configure the environment variables required by the application.

For example:

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
```

Use the actual environment variable names expected by the application. Never commit database credentials, session secrets, or other sensitive configuration values to GitHub.

**5. Start the application**

```bash
npm start
```

If the project does not define a start script, run:

```bash
node index.js
```

**6. Open the application**

Navigate to:

```text
http://localhost:3000/
```

The application should now be accessible locally.

## Database

Damera Creatives uses MongoDB as its database solution.

The database is responsible for maintaining persistent application data, including:

- User account information.
- Published blog posts.
- Other application data required by the platform.

MongoDB provides a flexible document-oriented data model that integrates with the Node.js backend.

## Deployment

The application is deployed through **Render**.

Live application:

https://damera.onrender.com/

The deployment configuration uses a Procfile to define the application startup process.

## Future Enhancements

Potential improvements to expand the application's functionality include:

- Implement full CRUD functionality for blog posts, including editing and deleting existing posts.
- Introduce a like and engagement system for published content.
- Improve user profile management.
- Enhance the user interface and overall user experience.
- Introduce a modern frontend framework such as React.
- Expand content management and search functionality.

## Author

**Dagmawi Megra**

- GitHub: [@CODA29](https://github.com/CODA29)
- Portfolio: [Personal Portfolio](https://coda29.github.io/portfolio/)

## License

This project is maintained as a personal software development project. Please contact the author for permission before redistributing or reusing substantial portions of the source code.
