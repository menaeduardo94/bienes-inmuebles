# Bienes Inmuebles

## Project Overview
The "Bienes Inmuebles" project aims to provide a comprehensive platform for managing real estate properties. It allows users to browse, add, and manage property listings efficiently.

## Architecture
The application is built using a modern stack:
- **Frontend**: React.js with Redux for state management.
- **Backend**: Node.js with Express framework.
- **Database**: MongoDB for data storage.
- **Deployment**: Utilizes Docker for containerization and deployment on cloud services.

### Key Components
- **User Authentication**: Secure login and registration system.
- **Property Management**: CRUD operations for property listings.
- **Search Functionality**: Advanced search features to filter properties based on various criteria.

## Setup Instructions
1. **Clone the repository**:  
   `git clone https://github.com/menaeduardo94/bienes-inmuebles.git`
2. **Navigate to the project directory**:  
   `cd bienes-inmuebles`
3. **Install dependencies**:  
   For the backend:  
   `npm install`  
   For the frontend:  
   `cd client`  
   `npm install`
4. **Run the application**:  
   For the backend:  
   `npm start`  
   For the frontend:  
   `npm start` in a separate terminal.

5. **Access the application**:  
   Open your web browser and go to `http://localhost:3000`
6. **Database Setup**:  
   Make sure you have MongoDB running. Update the connection string in the backend config before starting the server.

### Note
Ensure you have Node.js and npm installed on your machine before starting the setup.