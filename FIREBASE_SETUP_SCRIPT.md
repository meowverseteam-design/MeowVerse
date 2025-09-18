# Firebase Setup Script for MeowSpace

## Step 1: Create/Verify Firebase Project

### If you have an existing Firebase project:
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your existing project
3. Skip to Step 3

### If you need to create a new Firebase project:
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **"Create a project"**
3. Enter project name: **"MeowSpace"**
4. Enable Google Analytics (optional)
5. Click **"Create project"**
6. Wait for project creation to complete

## Step 2: Enable Required Services

### Enable Firestore Database:
1. In Firebase Console, click **"Firestore Database"**
2. Click **"Create database"**
3. Choose **"Start in test mode"**
4. Select a location close to your users
5. Click **"Done"**

### Enable Firebase Storage:
1. In Firebase Console, click **"Storage"**
2. Click **"Get started"**
3. Choose **"Start in test mode"**
4. Select a location close to your users
5. Click **"Done"**
6. **Wait 2-3 minutes** for bucket creation

## Step 3: Add Android App

1. In Firebase Console, click the **Android icon** (📱)
2. Enter package name: `com.example.admin`
3. Enter app nickname: **"MeowSpace"**
4. Click **"Register app"**
5. **Download the google-services.json file**

## Step 4: Configure Security Rules

### Firestore Rules:
1. Go to **Firestore Database** → **Rules**
2. Replace with:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /posts/{postId} {
      allow read, write: if true;
    }
  }
}
```
3. Click **"Publish"**

### Storage Rules:
1. Go to **Storage** → **Rules**
2. Replace with:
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

## Step 5: Add File to Android Project

1. **Place google-services.json in the correct location:**
   ```
   YourProject/
   ├── app/
   │   ├── google-services.json  ← Place here
   │   ├── build.gradle.kts
   │   └── src/
   └── build.gradle.kts
   ```

2. **Sync project in Android Studio:**
   - Click **"Sync Now"** when prompted
   - Or go to **File** → **Sync Project with Gradle Files**

## Step 6: Test Configuration

1. **Run the app**
2. **Check Logcat** for these messages:
   - ✅ `google-services.json found`
   - ✅ `Firebase App initialized`
   - ✅ `Firebase Storage initialized successfully`
   - ✅ `Storage bucket is properly configured`

## Troubleshooting

### If "google-services.json not found":
- Make sure file is in `app/` folder (not in subfolders)
- Check file name spelling (exactly `google-services.json`)
- Sync project after adding file

### If "Storage bucket is null":
- Wait 2-3 minutes after enabling Storage
- Download new `google-services.json` after bucket creation
- Check Storage rules are published

### If "Permission denied":
- Verify rules are published
- Wait a few minutes for rules to take effect
- Check internet connection

## Success Indicators

When everything works:
- ✅ App runs without Firebase errors
- ✅ Posts can be created with images
- ✅ Images appear in Firebase Console → Storage
- ✅ Post data appears in Firebase Console → Firestore Database
