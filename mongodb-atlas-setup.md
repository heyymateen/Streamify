# MongoDB Atlas Setup Guide

## Creating a MongoDB Atlas Cluster

1. **Sign up or log in to MongoDB Atlas**
   - Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
   - Sign up for a free account or log in if you already have one

2. **Create a new project**
   - Click on "Projects" in the top navigation
   - Click "New Project"
   - Name your project (e.g., "SilverTube")
   - Click "Create Project"

3. **Create a new cluster**
   - Click "Build a Database"
   - Choose the free tier option (M0)
   - Select your preferred cloud provider and region (choose one closest to your users)
   - Click "Create Cluster"

4. **Set up database access**
   - In the left sidebar, click on "Database Access"
   - Click "Add New Database User"
   - Choose "Password" authentication method
   - Enter a username and a secure password
   - Set user privileges to "Read and Write to Any Database"
   - Click "Add User"

5. **Set up network access**
   - In the left sidebar, click on "Network Access"
   - Click "Add IP Address"
   - To allow access from anywhere (for Render deployment), click "Allow Access From Anywhere"
   - Click "Confirm"

6. **Get your connection string**
   - Once your cluster is created, click "Connect"
   - Choose "Connect your application"
   - Copy the connection string
   - Replace `<password>` with your database user's password
   - Replace `<dbname>` with `silvertube`

7. **Update your backend environment variables**
   - Open your Render dashboard
   - Go to your backend service
   - Navigate to the "Environment" tab
   - Add/update the `MONGODB_URL` variable with your connection string

## Database Structure

The application uses the following collections:

- users
- videos
- comments
- likes
- subscriptions
- tweets
- playlists
- videoViews

These collections will be automatically created when the application first interacts with the database.