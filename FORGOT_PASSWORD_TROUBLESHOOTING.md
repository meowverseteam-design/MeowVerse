# Forgot Password Troubleshooting Guide

## 🚨 **Step-by-Step Debugging Process**

### **Step 1: Check Firebase Console Configuration**

#### **1.1 Verify Email/Password Authentication is Enabled**
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: `meowversedb-b97ce`
3. Navigate to **Authentication** → **Sign-in method**
4. **CRITICAL**: Ensure "Email/Password" is **ENABLED** with a green checkmark
5. If not enabled, click on it and **enable** it, then **Save**

#### **1.2 Check Email Templates**
1. Go to **Authentication** → **Templates**
2. Click on **"Password reset"** template
3. Verify the template is properly configured
4. Check that the "From" address shows: `noreply@meowversedb-b97ce.firebaseapp.com`

### **Step 2: Test with Debug Logging**

I've added comprehensive debug logging to help identify the issue. Now follow these steps:

#### **2.1 Enable Logcat Monitoring**
1. Open Android Studio
2. Go to **View** → **Tool Windows** → **Logcat**
3. Filter by tag: `ForgotPasswordActivity` or `AuthHelper`

#### **2.2 Test the Forgot Password Feature**
1. Run your app
2. Navigate to Forgot Password screen
3. Enter a test email address
4. Click "Send Reset Link"
5. Watch the Logcat output for debug messages

### **Step 3: Common Issues and Solutions**

#### **Issue 1: "Email/Password not enabled"**
**Symptoms**: Error message about authentication method not enabled
**Solution**: 
1. Go to Firebase Console → Authentication → Sign-in method
2. Enable "Email/Password" provider
3. Save changes

#### **Issue 2: "User not found"**
**Symptoms**: "No account found with this email address"
**Solutions**:
1. Verify the email is registered in Firebase Authentication
2. Check Firebase Console → Authentication → Users
3. Ensure the email exists in your user database

#### **Issue 3: "Network error"**
**Symptoms**: Network connectivity issues
**Solutions**:
1. Check internet connection
2. Verify google-services.json is in the correct location
3. Check Firebase project configuration

#### **Issue 4: "Invalid email format"**
**Symptoms**: Email validation fails
**Solutions**:
1. Ensure email follows standard format: user@domain.com
2. Check for extra spaces or special characters
3. Verify the email input field is properly configured

#### **Issue 5: "Too many requests"**
**Symptoms**: Rate limiting error
**Solutions**:
1. Wait a few minutes before trying again
2. Check Firebase Console for rate limiting settings
3. Implement proper rate limiting in your app

### **Step 4: Debug Log Analysis**

Look for these log messages in Logcat:

#### **Success Flow**:
```
D/ForgotPasswordActivity: Reset password requested for email: test@example.com
D/ForgotPasswordActivity: Email validation passed, proceeding with reset request
D/AuthHelper: Password reset email sent successfully to: test@example.com
D/ForgotPasswordActivity: Password reset email sent successfully to: test@example.com
```

#### **Error Flow**:
```
D/ForgotPasswordActivity: Reset password requested for email: test@example.com
D/ForgotPasswordActivity: Email validation passed, proceeding with reset request
E/AuthHelper: Password reset failed: [ERROR_MESSAGE]
E/ForgotPasswordActivity: Password reset failed with error: [ERROR_MESSAGE]
```

### **Step 5: Firebase Console Verification**

#### **5.1 Check Authentication Users**
1. Go to Firebase Console → Authentication → Users
2. Verify the email you're testing exists
3. Check if the user account is active

#### **5.2 Check Email Delivery**
1. Go to Firebase Console → Authentication → Users
2. Look for the user you're testing
3. Check if there are any delivery issues

#### **5.3 Check Project Configuration**
1. Go to Firebase Console → Project Settings
2. Verify your app is properly configured
3. Check that google-services.json matches your project

### **Step 6: Test with Different Scenarios**

#### **6.1 Test with Valid Email**
1. Use an email that exists in your Firebase Authentication
2. Check if reset email is received
3. Verify the reset link works

#### **6.2 Test with Invalid Email**
1. Use a non-existent email
2. Verify appropriate error message is shown
3. Check that no email is sent

#### **6.3 Test with Malformed Email**
1. Use an email with invalid format (e.g., "test@")
2. Verify validation error is shown
3. Check that no request is sent to Firebase

### **Step 7: Manual Testing Checklist**

- [ ] Firebase Console → Authentication → Sign-in method: Email/Password enabled
- [ ] Firebase Console → Authentication → Templates: Password reset template configured
- [ ] App compiles without errors
- [ ] Forgot Password screen loads correctly
- [ ] Email input field accepts text
- [ ] Button responds to clicks
- [ ] Validation works for empty email
- [ ] Validation works for invalid email format
- [ ] Loading state shows when button is clicked
- [ ] Success message appears for valid email
- [ ] Error message appears for invalid scenarios
- [ ] Reset email is received in inbox/spam folder
- [ ] Reset link in email works correctly

### **Step 8: If Still Not Working**

If the issue persists after following all steps:

1. **Check Logcat Output**: Look for specific error messages
2. **Verify Firebase Project**: Ensure you're using the correct project
3. **Test with Simple Email**: Try with a basic email like test@gmail.com
4. **Check Network**: Ensure device has internet connectivity
5. **Restart App**: Close and reopen the app
6. **Clear App Data**: Clear app data and try again

### **Step 9: Contact Information**

If you need further assistance, provide:
1. Logcat output with error messages
2. Screenshot of Firebase Console configuration
3. Description of exact steps that fail
4. Email address you're testing with (if safe to share)
