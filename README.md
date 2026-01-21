# Flutter Auth App

A simple Flutter login and registration flow that matches the requirements for
email/username login, password validation, registration form validation, and
navigation links between screens.

## Features

- Login screen with:
  - Email or username field
  - Password field with visibility toggle
  - "Forgot Password" link (UI only)
  - "Register" link to the registration screen
  - Inline validation and demo auth error messaging
- Registration screen with:
  - Name, email, password, confirm password fields
  - Password and confirm password validation
  - "Back to Login" link
  - Inline validation and demo auth error messaging
- Material 3 UI and clean responsive layout

## Project Structure

```
lib/
  main.dart
  screens/
    login_page.dart
    register_page.dart
```

## Getting Started

### Prerequisites

- Flutter SDK installed (3.32+ recommended)
- One of: iOS simulator, Android emulator/device, or Chrome for web

### Install Dependencies

```
flutter pub get
```

### Run the App

Pick a target and run:

```
flutter run
```

Or explicitly run for web:

```
flutter run -d chrome
```

## Demo Validation Rules

- Login:
  - Identifier required; if it contains "@", it must look like an email
  - Password required and at least 6 characters
  - Demo auth error if identifier contains "error" or password is "password"
- Register:
  - Name required, at least 2 characters
  - Email required and must be valid
  - Password required, at least 8 characters
  - Confirm password must match
  - Demo auth error if email contains "taken" or ends with "@taken.com"

## Notes

- This project is UI-focused and does not include real authentication.
- Firebase/Auth or state management can be added if needed.
