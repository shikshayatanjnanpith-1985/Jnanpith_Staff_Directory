# Jnanpith Shikshayatan Staff Directory

## Overview
The Jnanpith Shikshayatan Staff Directory is a web application designed to manage staff details for the Jnanpith Shikshayatan institution. It features an admin and user login system, allowing for secure access to staff information and management functionalities.

## Features
- **User Authentication**: Secure login system for both admins and users.
- **Staff Management**: Admins can add, edit, and delete staff details.
- **Staff Directory**: Users can view a list of all staff members and detailed information about each staff member.
- **Image Uploads**: Capability to upload ID photos and signatures for staff members.

## Project Structure
The project is divided into two main parts: the client-side application built with React and the server-side application built with Node.js and Express.

### Client
- **src**: Contains the main application code.
  - **pages**: Components for different pages (Login, Admin Dashboard, User Dashboard, Staff List, Staff Detail).
  - **components**: Reusable components (Navbar, Staff Form, Image Uploader).
  - **services**: API service for making requests to the server.
  - **types**: TypeScript types and interfaces.

### Server
- **src**: Contains the server application code.
  - **controllers**: Logic for handling requests (authentication and staff management).
  - **routes**: Defines the API endpoints.
  - **models**: Database models for staff data.
  - **services**: Business logic for authentication and staff management.
  - **middleware**: Middleware for authentication and file uploads.
  - **utils**: Utility functions for validation.

## Setup Instructions
1. Clone the repository:
   ```
   git clone <repository-url>
   cd jnanpith-shikshayatan-staff-directory
   ```

2. Install dependencies for the client:
   ```
   cd client
   npm install
   ```

3. Install dependencies for the server:
   ```
   cd server
   npm install
   ```

4. Configure environment variables:
   - Copy `.env.example` to `.env` and update the values as needed.

5. Start the server:
   ```
   cd server
   npm start
   ```

6. Start the client:
   ```
   cd client
   npm start
   ```

## Usage
- Access the application in your web browser at `http://localhost:3000`.
- Use the login page to authenticate as an admin or user.
- Admins can manage staff details through the Admin Dashboard.
- Users can view staff information through the User Dashboard.

## Contributing
Contributions are welcome! Please submit a pull request or open an issue for any enhancements or bug fixes.

## License
This project is licensed under the MIT License.