# Lab 10: Firebase Practice Exercises

## Author
Abdusamad Nigmatov (220063)

## Project Structure
```
lab-10/
├── lib/
│   └── main.dart          # Main application file with all exercises
├── pubspec.yaml           # Dependencies configuration
└── README.md              # This file
```

## Dependencies
- `firebase_core: ^3.8.0` - Firebase core package
- `firebase_auth: ^5.3.1` - Firebase Authentication

## Firebase Setup Instructions

### 1. Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project" or select an existing project
3. Follow the setup wizard

### 2. Enable Authentication

1. In Firebase Console, go to **Authentication**
2. Click **Get Started**
3. Enable **Email/Password** authentication method
4. Save changes

### 3. Configure Firebase for Flutter

#### Option A: Using FlutterFire CLI (Recommended)

1. Install FlutterFire CLI:
   ```bash
   dart pub global activate flutterfire_cli
   ```

2. Configure Firebase:
   ```bash
   flutterfire configure
   ```

3. Select your Firebase project and platforms (Android, iOS, Web)

4. This will generate `lib/firebase_options.dart` automatically

5. Update `lib/main.dart` to use the generated options:
   ```dart
   import 'firebase_options.dart';
   
   void main() async {
     WidgetsFlutterBinding.ensureInitialized();
     await Firebase.initializeApp(
       options: DefaultFirebaseOptions.currentPlatform,
     );
     runApp(const MyApp());
   }
   ```

#### Option B: Manual Configuration

Update the FirebaseOptions in `lib/main.dart` with your Firebase project credentials:

```dart
await Firebase.initializeApp(
  options: const FirebaseOptions(
    apiKey: 'YOUR_API_KEY',
    appId: 'YOUR_APP_ID',
    messagingSenderId: 'YOUR_MESSAGING_SENDER_ID',
    projectId: 'YOUR_PROJECT_ID',
  ),
);
```

You can find these values in:
- Firebase Console → Project Settings → Your apps

### 4. Platform-Specific Setup

#### Android Setup
- Minimum SDK version: 21 (check `android/app/build.gradle`)
- Download `google-services.json` from Firebase Console
- Place it in `android/app/`

#### iOS Setup
- Download `GoogleService-Info.plist` from Firebase Console
- Place it in `ios/Runner/`
- Update `ios/Podfile` if needed

## Exercises Implementation

### Exercise 1: Create a Sign-In Screen (8 points)
- ✅ Two TextFormFields: Email and Password
- ✅ A Login button
- ✅ Simple Column layout with padding
- ✅ Validate empty fields and show error messages

### Exercise 2: Create a Sign-Up Screen (8 points)
- ✅ Fields: Email, Password, Confirm Password
- ✅ Register button
- ✅ Basic validation (non-empty, password match)
- ✅ Design UI with rounded TextFormFields and themed button

### Exercise 3: Connect Sign-Up to Firebase (12 points)
- ✅ On pressing Register, create a Firebase user
- ✅ Show success/failure using SnackBar
- ✅ Display email of signed-in user after registration

### Exercise 4: Connect Sign-In to Firebase (12 points)
- ✅ On pressing Login, authenticate with Firebase
- ✅ Navigate to a new HomeScreen on success
- ✅ Show error message if login fails

### Exercise 5: Implement Password Reset (8 points)
- ✅ Add a "Forgot Password?" link on login screen
- ✅ Open a ResetPasswordScreen with email input
- ✅ Send password reset email using Firebase
- ✅ Show confirmation with SnackBar

### Exercise 6: Create a Home Screen (10 points)
- ✅ Display welcome message: Hello, [User Email]!
- ✅ Add a Logout button
- ✅ Style UI using Container, Padding, and colors

### Exercise 7: Add Profile Update (10 points)
- ✅ Allow changing display name and profile photo URL
- ✅ Update Firebase user profile
- ✅ Display updated info on home screen

### Exercise 8: Custom Button Widgets (8 points)
- ✅ Create a reusable custom button widget
- ✅ Add hover/press effect (scale animation)
- ✅ Replace Login and Register buttons with custom widget

### Exercise 9: Implement Loading Indicator (12 points)
- ✅ Show CircularProgressIndicator while signing in/registering
- ✅ Disable buttons until request completes
- ✅ Improve UX with proper feedback

### Exercise 10: Form Validation and UI Polish (12 points)
- ✅ Validate email format
- ✅ Validate password strength (min 6 characters)
- ✅ Add consistent padding, colors, and text styles
- ✅ Make the app visually appealing with Flutter themes

## Features

### Authentication Flow
- **Sign In**: Email/password authentication
- **Sign Up**: User registration with email/password
- **Password Reset**: Send reset email via Firebase
- **Auto-login**: Persistent authentication state
- **Logout**: Sign out and redirect to login

### Custom Components
- **CustomButton**: Reusable button with scale animation
- **Form Validation**: Email format and password strength
- **Loading States**: Visual feedback during async operations

### UI/UX Features
- Material Design 3 theming
- Smooth animations and transitions
- Error handling with user-friendly messages
- Responsive layout
- Password visibility toggle
- Profile management

## How to Run

1. **Set up Firebase** (see Firebase Setup Instructions above)

2. **Install dependencies**:
   ```bash
   flutter pub get
   ```

3. **Run the app**:
   ```bash
   flutter run
   ```

## Testing the App

1. **Sign Up**:
   - Tap "Sign Up"
   - Enter email and password (min 6 characters)
   - Confirm password
   - Tap "Register"
   - You'll be automatically signed in

2. **Sign In**:
   - Enter registered email and password
   - Tap "Login"
   - You'll be redirected to Home screen

3. **Password Reset**:
   - On login screen, tap "Forgot Password?"
   - Enter your email
   - Check your inbox for reset link

4. **Update Profile**:
   - On Home screen, update display name or photo URL
   - Tap "Update Profile"
   - Changes are saved to Firebase

5. **Logout**:
   - Tap "Logout" button
   - You'll be redirected to login screen

## Error Handling

The app handles various Firebase authentication errors:
- Invalid email format
- Weak password
- User not found
- Wrong password
- Email already in use
- Network errors

All errors are displayed as user-friendly SnackBar messages.

## Security Notes

- Never commit Firebase credentials to version control
- Use environment variables or secure configuration files
- Enable Firebase Security Rules for production
- Validate all inputs on both client and server side

## Troubleshooting

### Web Support Not Enabled
If you see "This application is not configured to build on the web":
```bash
flutter create .
```
This will add web support to your project.

### Firebase Web Compilation Errors
If you encounter compilation errors on web:
1. Update Firebase packages to compatible versions:
   ```bash
   flutter pub upgrade firebase_core firebase_auth
   ```

2. Run clean build:
   ```bash
   flutter clean
   flutter pub get
   ```

3. Make sure you're using compatible versions:
   - `firebase_core: ^3.8.0`
   - `firebase_auth: ^5.3.1`

4. If errors persist, try running on Android/iOS instead of web:
   ```bash
   flutter run -d android
   # or
   flutter run -d ios
   ```

### Firebase not initialized
- Check if `firebase_options.dart` is generated correctly
- Verify Firebase project configuration
- Ensure all platform-specific setup is complete
- For web, make sure Firebase is configured in Firebase Console

### Authentication not working
- Verify Email/Password is enabled in Firebase Console
- Check internet connection
- Review error messages in console
- Ensure Firebase is properly initialized before using auth methods

### Build errors
- Run `flutter clean` and `flutter pub get`
- Ensure minimum SDK versions are correct
- Check platform-specific configuration files
- For web, ensure `index.html` has Firebase SDK scripts (if not using FlutterFire CLI)

## Notes

- The app uses Firebase Authentication for user management
- Authentication state is automatically managed via StreamBuilder
- All forms include proper validation
- Loading indicators provide visual feedback
- Custom button widget provides consistent UI/UX

