# Firebase Setup Guide for MeowSpace

## Overview
This guide will help you set up Firebase for the MeowSpace app to enable online data storage and image uploads.

## Prerequisites
- Google account
- Android Studio project with the MeowSpace app

## Step 1: Create Firebase Project

1. **Go to Firebase Console**
   - Visit [https://console.firebase.google.com/](https://console.firebase.google.com/)
   - Sign in with your Google account

2. **Create New Project**
   - Click "Create a project"
   - Enter project name: "MeowSpace" (or your preferred name)
   - Enable Google Analytics (optional)
   - Click "Create project"

## Step 2: Add Android App to Firebase

1. **Add Android App**
   - In Firebase console, click the Android icon
   - Enter package name: `com.example.admin`
   - Enter app nickname: "MeowSpace"
   - Click "Register app"

2. **Download Configuration File**
   - Download the `google-services.json` file
   - Place it in the `app/` directory of your Android project
   - **Important**: This file contains sensitive information, don't share it publicly

## Step 3: Enable Firebase Services

### Firestore Database
1. In Firebase console, go to "Firestore Database"
2. Click "Create database"
3. Choose "Start in test mode" (for development)
4. Select a location close to your users
5. Click "Done"

### Firebase Storage
1. In Firebase console, go to "Storage"
2. Click "Get started"
3. Choose "Start in test mode" (for development)
4. Select a location close to your users
5. Click "Done"
6. **Important**: Wait for the storage bucket to be fully created (may take a few minutes)

## Step 4: Security Rules (Optional but Recommended)

### Firestore Rules
Go to Firestore Database > Rules and update with:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /posts/{postId} {
      allow read, write: if true; // For testing - change to proper auth later
    }
  }
}
```

### Storage Rules
Go to Storage > Rules and update with:
```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /post_images/{imageId} {
      allow read, write: if true; // For testing - change to proper auth later
    }
  }
}
```

## Step 5: Test the Connection

1. **Build and Run**
   - Sync your project in Android Studio
   - Build and run the app
   - Try creating a post with an image

2. **Verify Data**
   - Check Firestore Database in Firebase console
   - You should see a "posts" collection with your post data
   - Check Storage for uploaded images

3. **Check Logs for Storage Connection**
   - In Android Studio, open Logcat
   - Filter by "FirebaseHelper" tag
   - Look for "Firebase Storage initialized successfully" message
   - If you see "Firebase Storage initialization failed", there's a configuration issue

## Troubleshooting

### Common Issues:

1. **"google-services.json not found"**
   - Make sure the file is in the `app/` directory
   - Sync project in Android Studio

2. **"Permission denied"**
   - Check Firestore and Storage rules
   - Make sure they allow read/write operations

3. **"Network error"**
   - Check internet connection
   - Verify Firebase project is active

4. **"Image upload failed"**
   - Check Storage rules
   - Verify Storage is enabled in Firebase console
   - Ensure storage bucket is fully created (wait a few minutes after enabling)
   - Check if you're using the correct Firebase project

5. **"Object does not exist at location"**
   - **Most Common Cause**: Firebase Storage is not properly enabled
   - Go to Firebase Console → Storage → Check if bucket exists
   - If bucket doesn't exist, click "Get started" and create it
   - Wait 2-3 minutes for bucket to be fully created
   - Verify `google-services.json` is from the correct Firebase project
   - Check Storage rules allow read/write operations

## Security Notes

⚠️ **Important**: The current setup uses "test mode" which allows anyone to read/write data. For production:

1. **Implement Authentication**
   - Add Firebase Authentication
   - Require users to sign in

2. **Update Security Rules**
   - Restrict access to authenticated users
   - Add proper validation rules

3. **Environment Variables**
   - Store sensitive data in environment variables
   - Don't commit `google-services.json` to public repositories

## Next Steps

1. **Add User Authentication**
   - Implement login/signup functionality
   - Link posts to user accounts

2. **Add Real-time Updates**
   - Use Firestore listeners for live updates
   - Show new posts without refreshing

3. **Add Post Interactions**
   - Like/unlike functionality
   - Comments system
   - Share posts

4. **Add Push Notifications**
   - Notify users of new posts
   - Alert for likes and comments

## Support

If you encounter issues:
1. Check Firebase console for error logs
2. Verify all dependencies are properly added
3. Ensure internet connectivity
4. Check Android Studio logs for detailed error messages
