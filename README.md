# KisanMitra CGC - Login Page

A modern and beautiful login page for the KisanMitra Android application.

## Features

### Login Page

- ✨ Modern Material Design UI
- 📱 Responsive layout with ScrollView for all screen sizes
- 🎨 Beautiful color scheme with green primary color (suitable for agricultural theme)
- 🔒 Secure password input field
- ✅ Input validation for email and password fields
- 🔔 Toast messages for user feedback
- 💳 Material Design Cards for input fields
- 🖼️ Icons for email and password fields
- 🔗 Clickable "Forgot Password" link
- 📝 "Sign Up" section for new users

## UI Components

### Layout Structure

- **Logo**: App icon displayed at the top
- **Welcome Text**: "Welcome Back!" greeting
- **Subtitle**: "Login to your KisanMitra account"
- **Email Input**: Card-based input with email icon
- **Password Input**: Card-based input with lock icon
- **Forgot Password**: Clickable link aligned to the right
- **Login Button**: Full-width Material Design button
- **Sign Up Section**: Text with clickable "Sign Up" link

### Color Scheme

- Primary: Green (#4CAF50) - Perfect for agricultural/farming app
- Primary Dark: #388E3C
- Accent: Orange (#FF9800)
- Background: Light gray (#F5F5F5)
- Text colors: Material Design standard colors

## Functionality

### Input Validation

- Validates that email field is not empty
- Validates that password field is not empty
- Shows error messages on the input fields
- Focuses on the field with error

### Login Process

1. User enters email/phone and password
2. Click Login button
3. Validation checks are performed
4. Button shows "Logging in..." state (disabled during process)
5. Simulated 1.5-second delay (replace with actual API call)
6. Success toast message displayed
7. Ready to navigate to home screen

## Files Modified/Created

### Layout Files

- `app/src/main/res/layout/activity_main.xml` - Main login layout

### Drawable Resources

- `app/src/main/res/drawable/bg_edit_text.xml` - Rounded background for input fields
- `app/src/main/res/drawable/bg_button.xml` - Rounded background for button
- `app/src/main/res/drawable/ic_email.xml` - Email icon
- `app/src/main/res/drawable/ic_password.xml` - Lock/password icon

### Values

- `app/src/main/res/values/colors.xml` - Color definitions
- `app/src/main/res/values/strings.xml` - String resources

### Java

- `app/src/main/java/cgc/project/kisanmitracgc/MainActivity.java` - Login logic

## How to Use

1. Open the project in Android Studio
2. Sync Gradle files
3. Run the app on an emulator or physical device
4. The login page will appear as the launcher activity

## Next Steps (TODO)

The following items are marked as TODO in the code for future implementation:

1. **Forgot Password Screen**: Implement password recovery functionality
2. **Sign Up Screen**: Create registration page for new users
3. **Authentication API**: Integrate with backend authentication service
4. **Home Activity**: Create the main dashboard after successful login
5. **Remember Me**: Add "Remember Me" checkbox for persistent login
6. **Social Login**: Optional integration with Google/Facebook login
7. **Email Validation**: Add proper email format validation
8. **Password Strength**: Add password requirements and strength indicator

## Dependencies

The project uses:

- AndroidX AppCompat
- Material Components for Android
- ConstraintLayout

All dependencies are already configured in `app/build.gradle.kts`.

## Testing

To test the login functionality:

1. Enter any text in both email and password fields
2. Click the Login button
3. You'll see a "Login successful!" toast message
4. Leave either field empty to test validation

**Note**: Currently, the login accepts any non-empty credentials for demo purposes. Replace the
`performLogin()` method with actual authentication logic.

## Screenshots

The login page features:

- Clean, modern design
- Material Design 3 principles
- Intuitive user interface
- Professional look suitable for a farming/agriculture app

---

**Developed for**: CGC Project - KisanMitra
**Platform**: Android (Min SDK: 24, Target SDK: 36)
