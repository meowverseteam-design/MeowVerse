# 🔥 Firebase Troubleshooting Guide - Profile Pictures

## 🎯 **What to Check in Firebase Console**

### **Step 1: Open Firebase Console**
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project
3. Go to **Firestore Database**

## 🔍 **Check 1: Firestore Collections Structure**

### **Collection: `posts`**
**What to look for:**
- Do posts have a `userId` field?
- Is the `userId` field populated with actual user IDs?

**Expected structure:**
```json
{
  "userId": "abc123def456",
  "username": "jhonna",
  "userEmail": "jhonna@example.com",
  "caption": "dhdhd",
  "imageData": "data:image/jpeg;base64,/9j/4AAQ...",
  "timestamp": "2024-01-01T12:00:00Z"
}
```

**❌ Problem if:**
- `userId` field is missing
- `userId` field is null or empty
- `userId` field contains wrong data

### **Collection: `parent_profiles`**
**What to look for:**
- Do user documents exist?
- Do documents have `imageData` field?
- Is `imageData` populated with base64 image data?

**Expected structure:**
```json
{
  "uid": "abc123def456",
  "name": "John Doe",
  "age": "25",
  "imageData": "data:image/jpeg;base64,/9j/4AAQ...",
  "updatedAt": "2024-01-01T12:00:00Z"
}
```

**❌ Problem if:**
- Document doesn't exist for the user
- `imageData` field is missing
- `imageData` field is null or empty

### **Collection: `users`**
**What to look for:**
- Do user documents exist?
- Do documents have `profileImageData` field?
- Is `profileImageData` populated with base64 image data?

**Expected structure:**
```json
{
  "uid": "abc123def456",
  "username": "jhonna",
  "email": "jhonna@example.com",
  "profileImageData": "data:image/jpeg;base64,/9j/4AAQ...",
  "lastUpdated": "2024-01-01T12:00:00Z"
}
```

**❌ Problem if:**
- Document doesn't exist for the user
- `profileImageData` field is missing
- `profileImageData` field is null or empty

## 🔒 **Check 2: Firestore Security Rules**

### **Current Rules (Should be):**
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Posts - public read, authenticated write
    match /posts/{postId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == resource.data.userId;
    }
    
    // Parent profiles - public read, owner write
    match /parent_profiles/{uid} {
      allow read: if request.auth != null;  // PUBLIC READ ACCESS
      allow write: if request.auth != null && request.auth.uid == uid;
    }
    
    // Users - public read, owner write
    match /users/{uid} {
      allow read: if request.auth != null;  // PUBLIC READ ACCESS
      allow write: if request.auth != null && request.auth.uid == uid;
    }
    
    // Cat profiles - public read, owner write
    match /cat_profiles/{id} {
      allow read: if request.auth != null;  // PUBLIC READ ACCESS
      allow create: if request.auth != null && request.resource.data.ownerUid == request.auth.uid;
      allow update, delete: if request.auth != null && resource.data.ownerUid == request.auth.uid;
    }
  }
}
```

### **How to Update Security Rules:**
1. Go to **Firestore Database** → **Rules** tab
2. Replace the existing rules with the rules above
3. Click **Publish**

## 🧪 **Check 3: Test Data Upload**

### **Test Profile Picture Upload:**
1. **In your app**, go to Profile screen
2. **Try to upload a profile picture**
3. **Check if upload succeeds**
4. **Go to Firebase Console** and verify:
   - Document was created/updated in `parent_profiles` collection
   - Document was created/updated in `users` collection
   - `imageData` or `profileImageData` field contains base64 data

### **Test Post Creation:**
1. **In your app**, create a new post
2. **Go to Firebase Console** and verify:
   - Post was created in `posts` collection
   - Post has `userId` field populated
   - `userId` matches the logged-in user's ID

## 🔍 **Check 4: Authentication Status**

### **Verify User Authentication:**
1. Go to **Authentication** in Firebase Console
2. Check if users are properly authenticated
3. Verify user IDs match between Authentication and Firestore

## 🚨 **Common Firebase Issues and Solutions**

### **Issue 1: Missing userId in Posts**
**Symptoms:** Posts exist but no `userId` field
**Solution:** 
1. Check if posts are being created correctly in the app
2. Verify the Post class is saving `userId` properly
3. Check if `AddPostActivity` is setting `userId` correctly

### **Issue 2: No Profile Data in Firestore**
**Symptoms:** Users exist in Authentication but no documents in `parent_profiles` or `users`
**Solution:**
1. Check if profile upload is working in the app
2. Verify `AuthHelper.updateUserProfileImage()` is being called
3. Check if `parentCreateProfile` is creating documents

### **Issue 3: Wrong Field Names**
**Symptoms:** Documents exist but field names don't match code expectations
**Solution:**
1. Check if field names in Firestore match what the code expects:
   - `parent_profiles` should have `imageData` field
   - `users` should have `profileImageData` field
2. Update either the code or the Firestore data to match

### **Issue 4: Security Rules Blocking Access**
**Symptoms:** Permission denied errors in logs
**Solution:**
1. Update security rules to allow public read access
2. Deploy the updated rules
3. Test with authenticated users

### **Issue 5: Base64 Data Format Issues**
**Symptoms:** Image data exists but can't be decoded
**Solution:**
1. Check if base64 data includes proper prefix: `data:image/jpeg;base64,`
2. Verify base64 data is valid
3. Test base64 decoding manually

## 🧪 **Manual Testing in Firebase Console**

### **Test 1: Check Post Data**
1. Go to `posts` collection
2. Open a post document
3. Verify it has `userId` field
4. Copy the `userId` value

### **Test 2: Check Profile Data**
1. Go to `parent_profiles` collection
2. Look for document with ID matching the `userId` from step 1
3. Check if it has `imageData` field
4. If not, go to `users` collection and check for `profileImageData`

### **Test 3: Verify Image Data**
1. If `imageData` or `profileImageData` exists, check if it's valid base64
2. Base64 data should start with `data:image/` and be very long
3. If it's short or doesn't start with `data:image/`, the upload failed

## 🎯 **Quick Fix Checklist**

### **If Profile Pictures Still Don't Show:**

1. **✅ Check posts have userId field**
2. **✅ Check parent_profiles collection has user documents**
3. **✅ Check users collection has user documents**
4. **✅ Check imageData/profileImageData fields exist and have data**
5. **✅ Check security rules allow public read access**
6. **✅ Check if users have actually uploaded profile pictures**
7. **✅ Check if profile upload process is working**

## 🚨 **Emergency Firebase Fix**

### **If Nothing Else Works:**
1. **Delete all posts** from `posts` collection
2. **Delete all profile data** from `parent_profiles` and `users` collections
3. **Update security rules** to the ones above
4. **Test profile upload** in the app
5. **Test post creation** in the app
6. **Check if new data is created correctly**

---

## 🎯 **What to Do Right Now:**

1. **Open Firebase Console**
2. **Check the collections** as described above
3. **Update security rules** if needed
4. **Test profile upload** in the app
5. **Tell me what you find** - this will help me provide the exact fix needed

The issue is likely one of these:
- **Missing userId in posts** (most common)
- **No profile data uploaded** (users haven't uploaded pictures)
- **Wrong security rules** (blocking public access)
- **Wrong field names** (code expects different field names than what's in Firestore)
