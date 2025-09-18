# Veterinarian Profile Save Troubleshooting Guide

## 🚨 **Current Issue**
Error: "Failed to save profile to cloud. Please try again."

This error occurs when trying to save veterinarian profile data to Firebase Firestore during the profile creation process.

## 🔍 **Diagnostic Steps**

### **Step 1: Check Logcat for Detailed Error Information**
1. Open Android Studio
2. Go to **View** → **Tool Windows** → **Logcat**
3. Filter by **"VetCreateProfile"** or **"Firebase"**
4. Look for these specific error messages:
   - `Error saving veterinarian profile to Firestore`
   - `Firestore error code: [CODE]`
   - `Error details: [MESSAGE]`

### **Step 2: Common Error Codes and Solutions**

#### **Error Code: PERMISSION_DENIED**
**Cause**: Firestore security rules are blocking the write operation
**Solution**:
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **"meowversedb-b97ce"**
3. Go to **Firestore Database** → **Rules**
4. Update rules to:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /veterinarians/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
5. Click **"Publish"**

#### **Error Code: UNAVAILABLE**
**Cause**: Network connectivity issues or Firebase service unavailable
**Solution**:
1. Check internet connection
2. Wait a few minutes and try again
3. Check [Firebase Status](https://status.firebase.google.com/)

#### **Error Code: NOT_FOUND**
**Cause**: User document doesn't exist in the users collection
**Solution**:
1. The user document should be created during account registration
2. Check if the AuthHelper is working properly
3. Verify the user is authenticated

#### **Error Code: ALREADY_EXISTS**
**Cause**: Document already exists (shouldn't happen with this flow)
**Solution**:
1. Use `set()` with merge option or `update()` instead
2. Check if user already has a profile

### **Step 3: Verify Firebase Configuration**

#### **Check google-services.json**
1. Verify file is in `app/google-services.json`
2. Check file contains correct project ID: `"meowversedb-b97ce"`
3. Ensure file is not corrupted

#### **Check Firebase Project Settings**
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select project: **"meowversedb-b97ce"**
3. Go to **Project Settings** (gear icon)
4. Verify Android app is registered with package: `com.example.admin`

#### **Check Firestore Database**
1. In Firebase Console, go to **Firestore Database**
2. Verify database exists and is in the correct region
3. Check if collections are accessible

### **Step 4: Test Firebase Connectivity**

#### **Add Test Code to MainActivity**
Add this code to test Firebase connectivity:

```java
// In MainActivity onCreate()
FirebaseFirestore db = FirebaseFirestore.getInstance();
Map<String, Object> testData = new HashMap<>();
testData.put("test", "value");
testData.put("timestamp", com.google.firebase.Timestamp.now());

db.collection("test").document("test").set(testData)
    .addOnSuccessListener(aVoid -> {
        Log.d("FirebaseTest", "Test write successful");
        Toast.makeText(this, "Firebase connection working!", Toast.LENGTH_SHORT).show();
    })
    .addOnFailureListener(e -> {
        Log.e("FirebaseTest", "Test write failed", e);
        Toast.makeText(this, "Firebase connection failed: " + e.getMessage(), Toast.LENGTH_LONG).show();
    });
```

## 🛠️ **Quick Fixes to Try**

### **Fix 1: Update Firestore Rules (Most Common)**
1. Go to Firebase Console → Firestore Database → Rules
2. Replace with:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```
3. Click **"Publish"**
4. Wait 1-2 minutes for rules to take effect

### **Fix 2: Check Authentication State**
Add this check before saving:
```java
FirebaseUser currentUser = auth.getCurrentUser();
if (currentUser == null) {
    Toast.makeText(this, "User not authenticated. Please sign in again.", Toast.LENGTH_LONG).show();
    return;
}
```

### **Fix 3: Use set() with merge option**
Replace the set() call with:
```java
db.collection(VETERINARIANS_COLLECTION).document(userId)
    .set(vetProfile, SetOptions.merge())
```

### **Fix 4: Check Network Permissions**
Ensure these permissions are in `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

## 📋 **Verification Checklist**

- [ ] Internet connection is working
- [ ] Firebase project is active
- [ ] Firestore Database is enabled
- [ ] Security rules allow write operations
- [ ] User is authenticated (Firebase Auth)
- [ ] google-services.json is in correct location
- [ ] Project is synced in Android Studio
- [ ] No build errors

## 🔄 **Alternative Solutions**

### **Solution 1: Use SharedPreferences Only (Temporary)**
If Firestore continues to fail, you can temporarily save only to SharedPreferences:
```java
// Comment out Firestore save and only use SharedPreferences
// saveVetProfileToFirestore(currentUser.getUid(), name, contact, email, specialty, clinicName, description);

Toast.makeText(this, "Profile created successfully!", Toast.LENGTH_SHORT).show();
Intent intent = new Intent(vetCreateProfile.this, vetProfile.class);
startActivity(intent);
finish();
```

### **Solution 2: Retry Mechanism**
Add automatic retry for failed saves:
```java
private void saveVetProfileToFirestoreWithRetry(String userId, Map<String, Object> vetProfile, int retryCount) {
    if (retryCount > 3) {
        Toast.makeText(this, "Failed to save after 3 attempts. Please try again later.", Toast.LENGTH_LONG).show();
        btnCreate.setEnabled(true);
        btnCreate.setText("CREATE");
        return;
    }
    
    db.collection(VETERINARIANS_COLLECTION).document(userId)
        .set(vetProfile)
        .addOnSuccessListener(aVoid -> {
            // Success handling
        })
        .addOnFailureListener(e -> {
            Log.e(TAG, "Retry " + retryCount + " failed: " + e.getMessage());
            // Retry after 2 seconds
            new Handler().postDelayed(() -> {
                saveVetProfileToFirestoreWithRetry(userId, vetProfile, retryCount + 1);
            }, 2000);
        });
}
```

## 📞 **Getting Help**

If the issue persists after trying all solutions:

1. **Check Logcat** for the exact error message and code
2. **Verify Firebase Console** shows the correct project setup
3. **Test with a simple Firestore write** to isolate the issue
4. **Check Firebase Status** for any service outages

## 🎯 **Expected Success Flow**

When working correctly, you should see in Logcat:
```
VetCreateProfile: Starting Firestore save for user: [UID]
VetCreateProfile: Vet profile data prepared: {userId=..., name=..., ...}
VetCreateProfile: Veterinarian profile saved to Firestore successfully
VetCreateProfile: Starting user document update for user: [UID]
VetCreateProfile: User document updates prepared: {displayName=..., userType=veterinarian, ...}
VetCreateProfile: User document updated with veterinarian information successfully
```

And the app should navigate to the veterinarian profile screen with a success message.
