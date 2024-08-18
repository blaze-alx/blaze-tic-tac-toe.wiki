# Web Tic Tac Toe

## Overview
The Web Tic Tac Toe project is a browser-based game designed to provide both single-player (against the computer) and multiplayer experiences. This project is part of a coding challenge that emphasizes the use of modern web development technologies and best practices.

### Project Objectives:
- **Single-player & Multiplayer Modes**: Allow users to play against the computer or with other players.
- **Real-time Interaction**: Implement real-time gameplay using Socket.IO.
- **Data Persistence**: Store user data, game stats, and more using a database.
- **Responsive Design**: Ensure the game is mobile-friendly and accessible on all devices.

## Technologies Used

### **Frontend**
- **React**: A JavaScript library for building user interfaces.
- **Tailwind CSS**: A utility-first CSS framework for styling.
- **Vite**: A fast build tool and development server for modern web projects.

### **Backend**
- **Express.js**: A minimal and flexible Node.js web application framework.
- **Socket.IO**: A library for real-time, bidirectional communication between web clients and servers.
- **MongoDB**: A NoSQL database for storing user data, game states, and statistics.

### **Development Tools**
- **Git & GitHub**: Version control and collaboration platform.
- **GitHub Projects**: Project management using issue tracking and boards.
- **ESLint & Prettier**: Tools for maintaining code quality and formatting.

## Project Structure

### **Directory Layout**
- **`/frontend`**: Contains all frontend-related code (React, Tailwind CSS).
- **`/backend`**: Contains all backend-related code (Express.js, Socket.IO, MongoDB).
- **`/docs`**: Documentation and resources for the project.

### **Branching Strategy**
We use a feature-branch workflow with the following key branches:
- **`main`**: Production-ready code.
- **`develop`**: Integration branch for testing new features before they are merged into `main`.
- **`feature/<feature-name>`**: Feature-specific branches for development.

For more details, refer to the [Contributing Guide](./CONTRIBUTING.md).

## Features

### **Game Modes**
- **Single-player**: Play against an AI opponent.
- **Multiplayer**: Play against other users in real-time using Socket.IO.

### **User Accounts**
- **Authentication**: Users can register and log in to track their game stats.
- **Profile Management**: Users can view and update their profile information.

### **Game Statistics**
- **Track Wins/Losses**: User stats are stored and displayed on their profile.
- **Leaderboard**: A global leaderboard showcasing top players.

## Installation & Setup

### **Prerequisites**
- **Node.js & npm**: Ensure Node.js and npm are installed on your machine.
- **MongoDB**: Install MongoDB or use a cloud-based MongoDB service.