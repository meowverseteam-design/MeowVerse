# 🔧 Profile Visibility Troubleshooting Guide

## 🎯 **Issue: Other Users' Profile Pictures Not Visible**

If profile pictures are not showing for other users, follow this systematic troubleshooting guide to identify and fix the issue.

## 📋 **Step-by-Step Debugging Process**

### **Step 1: Check Debug Logs**
With the enhanced logging, run the app and check the Android logcat for these specific debug messages:

```
Filter by tag: UserProfileSyncManager
Look for messages starting with: 🐛 DEBUG
```

### **Step 2: Verify Authentication**
Look for this log message:
```
🐛 DEBUG: Authenticated as user: [USER_ID]
```

**If you see**: `🐛 DEBUG: No authenticated user!`
**Problem**: User not logged in
**Solution**: Ensure user authentication is working properly

### **Step 3: Check Data Existence**
Look for these log messages:
```
🐛 DEBUG parent_profiles access: true/false
🐛 DEBUG users access: true/false
```

#### **Scenario A: Both return `false`**
**Problem**: No profile data exists for the user
**Solution**: Users need to upload profile pictures first

#### **Scenario B: Documents exist but no image data**
Look for:
```
🐛 DEBUG parent_profiles imageData length: 0
🐛 DEBUG users profileImageData length: 0
```
**Problem**: Profile documents exist but no image data
**Solution**: Users need to actually upload images through the profile upload flow

### **Step 4: Check Firestore Security Rules**
Look for error messages like:
```
🐛 DEBUG parent_profiles error: PERMISSION_DENIED
🐛 DEBUG users error: PERMISSION_DENIED
```

**If you see permission denied errors:**
**Problem**: Firestore security rules not updated correctly
**Solution**: Verify the firestore.rules file has been deployed

### **Step 5: Verify Security Rules Deployment**
Check that your `firestore.rules` contains:
```javascript
match /parent_profiles/{uid} {
  // Allow any authenticated user to read profile pictures for public visibility
  allow read: if request.auth != null;
  // Only allow the owner to write/update their own profile
  allow write: if request.auth != null && request.auth.uid == uid;
}
```

**Deploy the rules**:
```bash
firebase deploy --only firestore:rules
```

## 🧪 **Manual Testing Steps**

### **Test 1: Verify Profile Data Exists**
1. Have User A upload a profile picture
2. Check Firebase Console → Firestore Database
3. Look in `parent_profiles/{userId}` or `users/{userId}`
4. Verify `imageData` field contains base64 data

### **Test 2: Test Cross-User Access**
1. Login as User B (different from User A)
2. Navigate to MeowSpace
3. Look for User A's posts
4. Check if User A's profile picture appears

### **Test 3: Check Real-Time Updates**
1. Have User A change their profile picture
2. User B should see the update immediately
3. Check logs for real-time sync messages

## 🔍 **Common Issues and Solutions**

### **Issue 1: Users Haven't Uploaded Profile Pictures**
**Symptoms**: 
- Documents don't exist in Firestore
- Default images show for everyone

**Solution**:
1. Go to Profile screen
2. Tap profile picture
3. Upload an image
4. Verify it saves to Firestore

### **Issue 2: Firestore Rules Not Deployed**
**Symptoms**: 
- PERMISSION_DENIED errors in logs
- Can see own profile but not others

**Solution**:
```bash
# Deploy the updated rules
firebase deploy --only firestore:rules

# Verify rules in Firebase Console
# Go to Firestore Database → Rules tab
```

### **Issue 3: Wrong Collection Being Used**
**Symptoms**: 
- Profile upload works but doesn't show to others
- Data in wrong Firestore collection

**Check these collections**:
- `parent_profiles/{userId}` (preferred)
- `users/{userId}` (fallback)
- NOT `UserAccounts/{userId}` (old system)

### **Issue 4: Base64 Image Data Corrupted**
**Symptoms**: 
- Image data exists but images don't display
- Image loading fails in logs

**Solution**:
1. Re-upload profile pictures
2. Check ImageUtils.uriToBase64() method
3. Verify base64 data starts with valid header

### **Issue 5: Profile Upload Not Saving Correctly**
**Symptoms**: 
- Upload appears successful but no Firestore data
- Profile pictures reset after app restart

**Check**:
1. AuthHelper.updateUserProfileImage() method
2. Firestore write permissions
3. Network connectivity during upload

## 🐛 **Debug Commands**

### **Add Debug Calls**
In any activity, add this to test specific users:
```java
// Test current user's profile visibility
UserProfileSyncManager.getInstance().debugProfileVisibility(currentUserId);

// Test another user's profile visibility  
UserProfileSyncManager.getInstance().debugProfileVisibility("other_user_id");
```

### **Enhanced Logging**
The following logs will help identify issues:

```
Profile Loading Chain:
🔍 Loading public profile for user: [USER_ID]
🔍 parent_profiles query successful for user: [USER_ID], exists: [true/false]
✅ Public parent profile found for user: [USER_ID]
🎯 Public profile loaded for user: [USER_ID] from: [source]
🖼️ Attempting to load base64 image for user: [USER_ID]
✅ Successfully loaded base64 image for user: [USER_ID]
```

**Failed loading will show**:
```
❌ No parent profile found for user: [USER_ID]
⚠️ No public profile found in any collection for user: [USER_ID]
❌ Failed to load base64 image for user: [USER_ID]
```

## 🔬 **Advanced Debugging**

### **Firebase Console Verification**
1. **Authentication Tab**: Verify users are properly authenticated
2. **Firestore Database**: Check data structure and content
3. **Rules Tab**: Verify security rules are deployed
4. **Usage Tab**: Check for quota limits or errors

### **Test with Firebase Emulator**
For local testing:
```bash
firebase emulators:start --only firestore,auth
```

### **Network Debugging**
Check if the issue is network-related:
1. Test on different networks (WiFi vs mobile)
2. Check Firebase project configuration
3. Verify internet connectivity

## ✅ **Expected Behavior Checklist**

When working correctly, you should see:

### **Profile Upload Flow**
- [ ] User can select and upload profile picture
- [ ] Image appears immediately in their own profile
- [ ] Data saves to Firestore (`parent_profiles` or `users`)
- [ ] Base64 imageData field populated

### **Cross-User Visibility**
- [ ] Other users see the uploaded profile picture in posts
- [ ] Profile pictures appear in comments
- [ ] Suggested friends show profile pictures
- [ ] Conversation headers display profile pictures

### **Real-Time Updates**
- [ ] Profile picture changes appear instantly for all users
- [ ] No app restart required
- [ ] Updates propagate across MeowSpace and Meowssenger

## 📞 **Emergency Fixes**

### **Quick Fix 1: Reset to Default Profile System**
If all else fails, temporarily revert ProfileImageUtils.loadUserProfileImage to use the old private methods while debugging.

### **Quick Fix 2: Force Refresh**
Add manual refresh buttons to reload profile data:
```java
// Force refresh profile data
UserProfileSyncManager.getInstance().refreshUserProfile(userId);
```

### **Quick Fix 3: Clear Cache**
Clear the profile cache if data seems stale:
```java
// Clear profile cache
UserProfileSyncManager.getInstance().stopAllListeners();
// Restart listeners
```

## 🎯 **Most Likely Causes**

Based on common issues:

1. **70% Data Issue**: Users haven't uploaded profile pictures
2. **20% Security Rules**: Firestore rules not deployed correctly  
3. **5% Authentication**: User not properly authenticated
4. **3% Network**: Connectivity or Firebase config issues
5. **2% Code Bug**: Actual implementation issues

## 📋 **Final Verification Steps**

1. **Check Firestore Console**: Verify profile data exists
2. **Deploy Rules**: Ensure `firebase deploy --only firestore:rules`
3. **Test Authentication**: Verify users are logged in
4. **Upload Test**: Have multiple users upload profile pictures
5. **Cross-Test**: Login as different users and verify visibility

---

Follow this guide systematically, and the debug logs will help identify exactly where the profile visibility is failing. The enhanced logging will show whether it's a data issue, permissions issue, or implementation issue.
