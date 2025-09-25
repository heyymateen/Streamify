# SilverTube Deployment Guide

## Overview

This repository contains a full-stack video sharing application (SilverTube) with a Node.js/Express backend and a React/Vite frontend. This guide will help you deploy the application on Render.

## Project Structure

- `/backend`: Node.js/Express backend with MongoDB
- `/frontend`: React/Vite frontend with Redux

## Deployment Files

The following files have been created to help with deployment:

1. **Render Configuration**
   - `/backend/render.yaml`: Configuration for deploying the backend on Render
   - `/frontend/render.yaml`: Configuration for deploying the frontend on Render

2. **Environment Variables**
   - `/backend/.env.production`: Template for backend production environment variables
   - `/frontend/.env.production`: Template for frontend production environment variables

3. **Setup Guides**
   - `/mongodb-atlas-setup.md`: Guide for setting up MongoDB Atlas
   - `/cloudinary-setup.md`: Guide for setting up Cloudinary
   - `/render-deployment-guide.md`: Comprehensive guide for deploying on Render

## Deployment Steps

1. **Set up external services**
   - Set up MongoDB Atlas by following the instructions in `mongodb-atlas-setup.md`
   - Set up Cloudinary by following the instructions in `cloudinary-setup.md`

2. **Deploy the application**
   - Follow the step-by-step instructions in `render-deployment-guide.md`

## Environment Variables

### Backend Environment Variables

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

### Frontend Environment Variables

```
VITE_BACKEND_URL=https://silvertube-backend.onrender.com/api/v1
BACKEND_URL=https://silvertube-backend.onrender.com/api/v1
```

## Important Notes

1. **Security**
   - Generate strong, unique secrets for `ACCESS_TOKEN_SECRET` and `REFRESH_TOKEN_SECRET`
   - Keep your Cloudinary API keys secure

2. **CORS Configuration**
   - Make sure to update the `CORS_ORIGIN` in the backend to match your frontend URL

3. **Database**
   - The application uses MongoDB with Mongoose
   - Collections will be created automatically

4. **File Storage**
   - User avatars, cover images, and videos are stored in Cloudinary

## Troubleshooting

If you encounter issues during deployment, refer to the troubleshooting section in `render-deployment-guide.md`.