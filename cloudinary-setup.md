# Cloudinary Setup Guide

## Setting Up Cloudinary for Production

Cloudinary is used in this application for storing and serving images and videos. Follow these steps to set up Cloudinary for your production environment:

1. **Sign up or log in to Cloudinary**
   - Go to [Cloudinary](https://cloudinary.com/)
   - Sign up for a free account or log in if you already have one

2. **Get your account details**
   - After logging in, you'll be taken to your dashboard
   - Look for the "Account Details" section
   - Note down the following information:
     - Cloud name
     - API Key
     - API Secret

3. **Configure upload settings (optional)**
   - Go to "Settings" > "Upload"
   - Configure upload presets if needed
   - Set up folder structure for better organization
   - Configure image transformations if required

4. **Update your backend environment variables**
   - Open your Render dashboard
   - Go to your backend service
   - Navigate to the "Environment" tab
   - Add/update the following variables with your Cloudinary details:
     - `CLOUDINARY_CLOUD_NAME`: Your cloud name
     - `CLOUDINARY_API_KEY`: Your API key
     - `CLOUDINARY_API_SECRET`: Your API secret

5. **Security considerations**
   - Set up upload restrictions in Cloudinary to prevent abuse
   - Consider setting up signed uploads for enhanced security
   - Monitor your usage to stay within free tier limits or budget

## Usage in the Application

The application uses Cloudinary for:

- User avatar images
- User cover images
- Video thumbnails
- Video files

The backend handles all interactions with Cloudinary through the utility functions in `src/utils/cloudinary.js`.