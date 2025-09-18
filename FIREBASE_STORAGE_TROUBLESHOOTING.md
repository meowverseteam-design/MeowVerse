# Firebase Storage Image Upload Troubleshooting Guide

## 🚨 **Current Issue**
You're getting "Image upload failed" error when trying to upload profile images.

## 🔍 **Diagnostic Steps**

### Step 1: Check Logcat Output
1. Open **Logcat** in Android Studio
2. Filter by these tags:
   - `FirebaseStorageHelper`
   - `ParentProfile`
   - `CatProfile`
3. Look for these specific messages:

**✅ Success Indicators:**
```
FirebaseStorageHelper: Firebase App initialized: [DEFAULT]
FirebaseStorageHelper: Firebase Storage initialized successfully
FirebaseStorageHelper: Storage bucket: your-project-id.appspot.com
ParentProfile: Starting image upload for user: [user-id]
ParentProfile: Upload path: parent_profiles/[user-id]/pfp_[uuid].jpg
```

**❌ Error Indicators:**
```
FirebaseStorageHelper: Storage bucket is null or empty
ParentProfile: Image upload failed: [specific error message]
```

### Step 2: Common Error Messages & Solutions

#### Error: "Object does not exist at location"
**Cause:** Firebase Storage bucket not created or not properly configured
**Solution:**
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project
3. Click **"Storage"** in left sidebar
4. If you see "Get started" → Click it and follow setup
5. Wait 2-3 minutes for bucket creation
6. Download new `google-services.json` from Project Settings
7. Replace file in your `app/` folder
8. Sync project in Android Studio

#### Error: "Permission denied"
**Cause:** Firebase Storage security rules are too restrictive
**Solution:**
1. Go to Firebase Console → Storage → Rules
2. Replace rules with:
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
4. Wait 2-3 minutes for rules to take effect

#### Error: "Network error" or "Connection failed"
**Cause:** Internet connection or Firebase project configuration issue
**Solution:**
1. Check internet connection
2. Verify you're using the correct Firebase project
3. Check if `google-services.json` is in the correct location (`app/` folder)
4. Ensure Firebase project is active (not suspended)

#### Error: "File too large"
**Cause:** Image file exceeds Firebase Storage limits
**Solution:**
1. Compress the image before upload
2. Use smaller image files (under 10MB recommended)
3. Consider implementing image compression in the app

### Step 3: Verify Firebase Configuration

#### Check google-services.json
1. Open `app/google-services.json`
2. Verify these fields exist and are correct:
```json
{
  "project_info": {
    "project_id": "your-project-id",
    "storage_bucket": "your-project-id.appspot.com"
  }
}
```

#### Check Firebase Console
1. Go to Firebase Console → Project Settings
2. Verify project ID matches your `google-services.json`
3. Check that Storage is enabled and shows as "Active"

### Step 4: Test Storage Connection

The app now includes automatic storage testing. When you open profile creation activities, check Logcat for:

```
FirebaseStorageHelper: Firebase Storage configuration check completed successfully
```

If you see errors, follow the specific error message guidance above.

## 🛠️ **Quick Fix Checklist**

- [ ] Firebase Storage bucket exists and is active
- [ ] Storage security rules allow read/write access
- [ ] `google-services.json` is in `app/` folder and up-to-date
- [ ] Project synced in Android Studio
- [ ] Internet connection is stable
- [ ] Image file is not too large (under 10MB)
- [ ] User is properly authenticated (logged in)

## 📱 **Testing Steps**

1. **Run the app** and check Logcat for configuration messages
2. **Try uploading a small image** (under 1MB)
3. **Check Firebase Console** → Storage for uploaded files
4. **Verify the bucket name** matches in logs

## 🆘 **Still Not Working?**

If you still get errors after following this guide:

1. **Copy the exact error message** from Logcat
2. **Check Firebase Console** → Storage for any error indicators
3. **Try creating a new Firebase project** and updating configuration
4. **Contact support** with:
   - Exact error message from Logcat
   - Firebase project ID
   - Screenshot of Firebase Console → Storage page

## ✅ **Success Indicators**

When everything is working correctly, you should see:
- ✅ "Profile saved" toast message
- ✅ Image appears in Firebase Console → Storage
- ✅ Profile data appears in Firebase Console → Firestore Database
- ✅ No error messages in Logcat
- ✅ Profile images load correctly in the profile view
