# Nike Shoes Store - MERN Stack Application

## Project Overview

Nike Shoes Store is a full-stack e-commerce web application built using the MERN Stack (MongoDB, Express.js, React.js, and Node.js). The application allows users to browse Nike shoe collections, view product details, and interact with a modern and responsive shopping interface.

The application was deployed on Microsoft Azure App Service with MongoDB Atlas serving as the cloud database.

---

## Technologies Used

### Frontend

* React.js
* React Router
* CSS3
* Axios

### Backend

* Node.js
* Express.js

### Database

* MongoDB Atlas

### Deployment

* Microsoft Azure App Service
* GitHub
* Git

---

## Features

* Responsive user interface
* Product listing page
* Product details page
* MongoDB database integration
* RESTful API implementation
* Cloud deployment on Azure
* Environment variable configuration for security

---

## Project Structure

```
nike-store/
│
├── client/
│   ├── public/
│   └── src/
│
├── server/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   └── server.js
│
├── .env
├── package.json
└── README.md
```

---

## Local Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/nike-store.git
cd nike-store
```

### Install Dependencies

Backend:

```bash
npm install
```

Frontend:

```bash
cd client
npm install
```

### Configure Environment Variables

Create a `.env` file in the root directory.

```env
MONGODB_URI=your_mongodb_atlas_connection_string
PORT=5000
```

### Run the Application

Backend:

```bash
npm start
```

Frontend:

```bash
cd client
npm start
```

Application URLs:

Frontend:

```
http://localhost:3000
```

Backend:

```
http://localhost:5000
```

---

## Deployment Process

### Step 1: MongoDB Atlas Setup

* Created a MongoDB Atlas account.
* Created a cloud database cluster.
* Generated a connection string.
* Added network access and database users.

### Step 2: Production Build

Generated the React production build:

```bash
npm run build
```

Copied the build folder into the backend public directory.

### Step 3: Azure App Service

* Created an Azure Web App.
* Selected Node.js runtime.
* Configured deployment source through GitHub/Local Git.
* Connected Azure App Service to the project repository.

### Step 4: Environment Variables

Configured application settings within Azure:

```env
MONGODB_URI=your_connection_string
NODE_ENV=production
```

### Step 5: Deployment

Pushed project files to the Azure deployment repository.

```bash
git add .
git commit -m "Deploy MERN application"
git push origin main
```

Azure automatically built and deployed the application.

---

## Testing

The deployed application was tested for:

* Frontend page rendering
* API connectivity
* MongoDB Atlas connection
* Product data retrieval
* Responsive design functionality

All major functionalities worked successfully after deployment.

---

## Challenges Encountered

* Configuring MongoDB Atlas network access.
* Managing environment variables securely.
* Connecting Azure App Service to the MERN backend.
* Ensuring frontend and backend communication after deployment.

---

## Lessons Learned

* Deploying full-stack applications to cloud platforms.
* Managing cloud databases using MongoDB Atlas.
* Using Azure App Service for web hosting.
* Configuring environment variables for production environments.
* Understanding CI/CD deployment workflows.

---

## Future Improvements

* User authentication and authorization.
* Shopping cart functionality.
* Payment gateway integration.
* Product search and filtering.
* Admin dashboard for inventory management.

---

## Author

Developed as part of a MERN Stack Cloud Deployment Project using Microsoft Azure and MongoDB Atlas.
