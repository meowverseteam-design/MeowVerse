# Troubleshooting: google-services.json Not Found

## 🚨 **Current Issue**
The app is showing "google-services.json not found! Please add it to the app/ folder."

## ✅ **Quick Fix Steps**

### **Step 1: Sync Project in Android Studio**
1. In Android Studio, go to **File** → **Sync Project with Gradle Files**
2. Wait for the sync to complete
3. Look for any error messages in the build output

### **Step 2: Clean and Rebuild**
1. Go to **Build** → **Clean Project**
2. Wait for clean to complete
3. Go to **Build** → **Rebuild Project**
4. Wait for rebuild to complete

### **Step 3: Verify File Location**
Make sure `google-services.json` is in the correct location:
```
YourProject/
├── app/
│   ├── google-services.json  ← Should be here
│   ├── build.gradle.kts
│   └── src/
```

### **Step 4: Check File Name**
- ✅ **Correct**: `google-services.json`
- ❌ **Wrong**: `google-services.json.txt`
- ❌ **Wrong**: `google_services.json`
- ❌ **Wrong**: `GoogleServices.json`

### **Step 5: Restart Android Studio**
1. Close Android Studio completely
2. Reopen Android Studio
3. Open your project
4. Let it sync automatically

## 🔍 **Debug Information**

### **Check Logcat for Details**
1. Run the app
2. Open **Logcat** in Android Studio
3. Filter by **"FirebaseConfigChecker"**
4. Look for these messages:
   - `Checking for google-services.json...`
   - `Checking location: [path]`
   - `✅ Found file at: [path]` or `❌ google-services.json not found`

### **Check Build Output**
1. In Android Studio, go to **View** → **Tool Windows** → **Build**
2. Look for any error messages related to Google Services

## 🛠️ **Advanced Fixes**

### **If Still Not Working:**

#### **Option 1: Re-download the File**
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **"meowversedb-b97ce"**
3. Go to **Project Settings** (gear icon)
4. Scroll to **"Your apps"**
5. Click on your Android app
6. Click **"Download google-services.json"**
7. Replace the existing file in `app/` folder

#### **Option 2: Check Gradle Plugin**
Make sure your `build.gradle.kts` has:
```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.google.gms.google.services)  // This line is important
}
```

#### **Option 3: Invalidate Caches**
1. Go to **File** → **Invalidate Caches and Restart**
2. Click **"Invalidate and Restart"**
3. Wait for Android Studio to restart

## 📋 **Verification Checklist**

- [ ] `google-services.json` is in `app/` folder
- [ ] File name is exactly `google-services.json`
- [ ] Project is synced in Android Studio
- [ ] Project is cleaned and rebuilt
- [ ] Android Studio is restarted
- [ ] No build errors in Build output
- [ ] Firebase App is initialized (check Logcat)

## 🎯 **Expected Results**

After following these steps, you should see in Logcat:
- ✅ `✅ Firebase App is initialized, which means google-services.json is working!`
- ✅ `Firebase App name: [DEFAULT]`
- ✅ `Firebase Project ID: meowversedb-b97ce`
- ✅ `✅ Storage bucket from Firebase: meowversedb-b97ce.firebasestorage.app`

## 🆘 **Still Not Working?**

If you still get the error after trying all steps:

1. **Check your internet connection**
2. **Verify Firebase project is active**
3. **Try creating a new Firebase project**
4. **Contact support with Logcat output**

The most common cause is that the project needs to be synced in Android Studio after adding the file.
