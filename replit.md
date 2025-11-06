# Multilingual Text Compression Tool

## Overview
This is a Flask web application that provides dictionary-based compression for multilingual text data using a custom LZW77 algorithm with hybrid dictionary approach. The application supports multiple character encodings (UTF-8, UTF-16, Latin-1) and provides a complete web interface for compression and decompression operations.

## Recent Changes
- **2025-09-26**: Successfully imported from GitHub and configured for Replit environment
- Installed Python 3.11 and all required dependencies (Flask, Flask-CORS, Flask-JWT-Extended, python-dotenv, bcrypt)
- Configured Flask app to run on 0.0.0.0:5000 with proper CORS settings for Replit proxy
- Initialized SQLite database with complete schema (users, files, compression_results, logs, system_stats, user_preferences)
- Set up Flask Server workflow on port 5000 with webview output
- Configured deployment settings for VM target

## Project Architecture

### Core Components
- **app.py**: Main Flask application with REST API endpoints for compression/decompression
- **compression_engine.py**: LZW77 compression algorithm implementation with multilingual dictionary support
- **setup_database.py**: Database initialization script
- **index.html**: Frontend web interface with authentication and file upload capabilities

### Database Schema
- **SQLite database** with comprehensive schema including:
  - User management (registration, authentication, preferences)
  - File tracking and compression results
  - Activity logging and system statistics
  - Database views for user statistics and recent activity

### Key Features
- User registration and JWT-based authentication
- File upload and compression using LZW77 algorithm
- Support for multiple text encodings (UTF-8, UTF-16, Latin-1)
- Decompression of .lzw files
- Download functionality for compressed/decompressed files
- User activity tracking and statistics
- Responsive web interface with Tailwind CSS

### Technology Stack
- **Backend**: Python 3.11, Flask, SQLite
- **Frontend**: HTML5, JavaScript, Tailwind CSS
- **Authentication**: Flask-JWT-Extended, bcrypt
- **File Processing**: Custom LZW77 compression algorithm

## Configuration
- **Environment**: Configured via .env file
- **Port**: 5000 (configured for Replit webview)
- **Database**: SQLite (multilingual_compression.db)
- **File Storage**: uploads/ and compressed/ directories

## Current State
- ✅ Application is running successfully on port 5000
- ✅ Database initialized with sample data
- ✅ Frontend accessible via Replit webview
- ✅ All dependencies installed and configured
- ✅ Ready for development and testing

## Future Development
- Users can register accounts and test compression functionality
- Support for additional file formats and compression algorithms
- Performance optimizations for large files
- Additional multilingual dictionaries and encoding support