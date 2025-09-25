# Render Deployment Guide for SilverTube

This guide will walk you through deploying the SilverTube application (both frontend and backend) on Render.

## Prerequisites

1. A Render account (sign up at [render.com](https://render.com) if you don't have one)
2. A MongoDB Atlas cluster (see `mongodb-atlas-setup.md`)
3. A Cloudinary account (see `cloudinary-setup.md`)
4. Your project code pushed to a Git repository (GitHub, GitLab, etc.)

## Deploying the Backend

1. **Log in to your Render dashboard**

2. **Create a new Web Service**
   - Click on "New" and select "Web Service"
   - Connect your Git repository
   - Navigate to your repository and select it

3. **Configure the service**
   - Name: `silvertube-backend` (or your preferred name)
   - Environment: `Node`
   - Region: Choose the region closest to your users
   - Branch: `main` (or your default branch)
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Instance Type: Free (or paid tier if needed)

4. **Set environment variables**
   - Scroll down to the "Environment" section
   - Add the following environment variables (replace with your actual values):
     ```
     PORT=3000
     MONGODB_URL=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/silvertube
     CORS_ORIGIN=https://silvertube-frontend.onrender.com
     ACCESS_TOKEN_SECRET=your_access_token_secret_here
     ACCESS_TOKEN_EXPIRY=1d
     REFRESH_TOKEN_SECRET=your_refresh_token_secret_here
     REFRESH_TOKEN_EXPIRY=10d
     CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
     CLOUDINARY_API_KEY=your_cloudinary_api_key
     CLOUDINARY_API_SECRET=your_cloudinary_api_secret
     ```

5. **Create the service**
   - Click "Create Web Service"
   - Render will start deploying your backend
   - Wait for the deployment to complete

6. **Verify the deployment**
   - Once deployed, click on your service
   - Copy the service URL (e.g., `https://silvertube-backend.onrender.com`)
   - Test the healthcheck endpoint: `https://silvertube-backend.onrender.com/api/v1/healthcheck`

## Deploying the Frontend

1. **Create a new Static Site**
   - From your Render dashboard, click "New" and select "Static Site"
   - Connect your Git repository if not already connected
   - Select the same repository

2. **Configure the static site**
   - Name: `silvertube-frontend` (or your preferred name)
   - Branch: `main` (or your default branch)
   - Build Command: `npm install && npm run build`
   - Publish Directory: `dist`
   - Region: Choose the same region as your backend

3. **Set environment variables**
   - Add the following environment variable:
     ```
     VITE_BACKEND_URL=https://silvertube-backend.onrender.com/api/v1
     ```
   - Replace the URL with your actual backend service URL

4. **Configure redirect rules**
   - Scroll down to the "Redirects/Rewrites" section
   - Add a new rule:
     - Source: `/*`
     - Destination: `/index.html`
     - Action: `Rewrite`

5. **Create the static site**
   - Click "Create Static Site"
   - Render will start deploying your frontend
   - Wait for the deployment to complete

6. **Verify the deployment**
   - Once deployed, click on your static site
   - Open the site URL in your browser
   - Verify that the application loads correctly

## Post-Deployment Steps

1. **Update CORS settings in backend**
   - If your frontend URL is different from what you initially set, update the `CORS_ORIGIN` environment variable in your backend service

2. **Test the full application**
   - Register a new user
   - Log in with the new user
   - Test various features (uploading videos, commenting, liking, etc.)

3. **Monitor your application**
   - Use Render's logs to monitor your application
   - Set up alerts for any issues

## Troubleshooting

### Backend Issues

1. **Connection to MongoDB fails**
   - Verify your MongoDB Atlas connection string
   - Check if you've whitelisted all IP addresses in MongoDB Atlas Network Access

2. **Cloudinary uploads fail**
   - Verify your Cloudinary credentials
   - Check Cloudinary upload settings

### Frontend Issues

1. **API calls fail**
   - Verify that `VITE_BACKEND_URL` is set correctly
   - Check if the backend is running
   - Check CORS settings in the backend

2. **Routing issues**
   - Verify that the redirect rule is set up correctly

## Scaling Considerations

1. **Upgrade plans**
   - If your application gets more traffic, consider upgrading from the free tier

2. **Database scaling**
   - Monitor your MongoDB Atlas usage and upgrade if necessary

3. **Media storage**
   - Monitor your Cloudinary usage and consider upgrading if you exceed free tier limits

## Maintenance

1. **Updating your application**
   - Push changes to your Git repository
   - Render will automatically redeploy your application

2. **Database backups**
   - Set up regular backups for your MongoDB Atlas database

3. **Environment variables**
   - Regularly rotate secrets (token secrets, API keys)
   - Update environment variables in Render when changed