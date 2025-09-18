# Firebase Storage Fix Guide

## The Problem
You're getting the error: **"Object does not exist at location"** when trying to upload images.

## Quick Fix Steps

### Step 1: Check Firebase Console
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project
3. Click **"Storage"** in the left sidebar
4. **If you see "Get started"** → Click it and follow the setup
5. **If you see a bucket** → Continue to Step 2

### Step 2: Verify Storage Bucket
1. In Firebase Console → Storage
2. Look for your storage bucket name (e.g., `your-project-id.appspot.com`)
3. Make sure it shows as "Active"

### Step 3: Check Security Rules
1. In Firebase Console → Storage → Rules
2. Make sure you have these rules:
```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if true;
    }
  }
}
```
3. Click **"Publish"**

### Step 4: Verify google-services.json
1. In Firebase Console → Project Settings (gear icon)
2. Scroll down to "Your apps"
3. Click on your Android app
4. Download a new `google-services.json`
5. Replace the file in your `app/` folder
6. Sync project in Android Studio

### Step 5: Test Configuration
1. Run the app
2. Open **Logcat** in Android Studio
3. Filter by **"FirebaseConfigChecker"**
4. Look for these messages:
   - ✅ `google-services.json found`
   - ✅ `Firebase App initialized`
   - ✅ `Firebase Storage initialized successfully`
   - ✅ `Storage bucket is properly configured`

## Common Issues & Solutions

### Issue 1: "google-services.json not found"
**Solution:**
- Download new `google-services.json` from Firebase Console
- Place it in the `app/` folder (not in any subfolder)
- Sync project in Android Studio

### Issue 2: "Storage bucket is null or empty"
**Solution:**
- Go to Firebase Console → Storage
- If no bucket exists, click "Get started"
- Wait 2-3 minutes for bucket creation
- Download new `google-services.json` after bucket is created

### Issue 3: "Permission denied"
**Solution:**
- Update Storage rules to allow read/write
- Make sure rules are published
- Wait a few minutes for rules to take effect

### Issue 4: Wrong Firebase Project
**Solution:**
- Verify you're using the correct Firebase project
- Check the project ID in `google-services.json`
- Make sure it matches your Firebase project

## Debug Information

The app now includes detailed logging. Check Logcat for:

1. **FirebaseConfigChecker** - Configuration status
2. **FirebaseHelper** - Storage operations
3. Look for error messages and success confirmations

## Test Steps

1. **Run the app** and check Logcat
2. **Try uploading a small image** (under 1MB)
3. **Check Firebase Console** → Storage for uploaded files
4. **Verify the bucket name** matches in logs

## Still Not Working?

If you still get errors:

1. **Check Logcat** for specific error messages
2. **Verify internet connection**
3. **Try a different Firebase project**
4. **Contact support** with the specific error messages from Logcat

## Success Indicators

When everything is working, you should see:
- ✅ "Post created successfully!" toast message
- ✅ Image appears in Firebase Console → Storage
- ✅ Post data appears in Firebase Console → Firestore Database
- ✅ No error messages in Logcat
