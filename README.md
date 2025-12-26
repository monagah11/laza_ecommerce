# laza_ecommerce 
# Laza - E-commerce Mobile App

A Flutter-based mobile e-commerce application with Firebase backend integration.

## 📱 Project Overview

**Project Name:** Laza E-commerce Mobile App  
**Platform:** iOS & Android (Flutter)  
**Course:** Mobile App Development - Fall 2025  
**Program:** Cybersecurity Program - Faculty of Computers and Data Science

## ✨ Features

- **User Authentication**
  - Email/Password signup and login
  - Password reset functionality
  - Auto-login (persistent login state)
  - Secure Firebase Authentication

- **Product Browsing**
  - Browse products from Platzi Fake Store API
  - Search products by name
  - View product details (image, title, price, description, category)
  - Pull-to-refresh product list

- **Shopping Cart**
  - Add products to cart
  - Update item quantities
  - Remove items from cart
  - View cart total
  - Mock checkout process

- **Favorites**
  - Add/remove products to favorites
  - View all favorite items
  - Persistent favorite storage in Firestore

- **User Profile**
  - View user email and ID
  - Logout functionality

## 🛠️ Tech Stack

- **Framework:** Flutter 3.x
- **Language:** Dart 3.x
- **Backend:** Firebase
  - Firebase Authentication (Email/Password)
  - Cloud Firestore (Database)
- **API:** Platzi Fake Store API
- **State Management:** Provider
- **Dependencies:**
  - `firebase_core: ^3.8.1`
  - `firebase_auth: ^5.3.3`
  - `cloud_firestore: ^5.5.0`
  - `http: ^1.2.0`
  - `shared_preferences: ^2.3.3`
  - `provider: ^6.1.2`
  - `cached_network_image: ^3.4.1`

## 📁 Project Structure
```
lib/
├── main.dart                       # App entry point
├── firebase_options.dart           # Firebase configuration
├── models/                         # Data models
│   ├── product_model.dart
│   ├── cart_item_model.dart
│   └── user_model.dart
├── services/                       # Business logic
│   ├── auth_service.dart          # Authentication service
│   ├── firestore_service.dart     # Database operations
│   └── api_service.dart           # API calls
├── screens/                        # UI screens
│   ├── auth/
│   │   ├── login_screen.dart
│   │   ├── signup_screen.dart
│   │   └── forgot_password_screen.dart
│   ├── home/
│   │   └── home_screen.dart
│   ├── product/
│   │   └── product_detail_screen.dart
│   ├── cart/
│   │   ├── cart_screen.dart
│   │   └── checkout_success_screen.dart
│   ├── favorites/
│   │   └── favorites_screen.dart
│   └── profile/
│       └── profile_screen.dart
├── widgets/                        # Reusable widgets (if any)
└── utils/                          # Utility functions (if any)
```

## 🚀 Installation & Setup

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Dart SDK (3.0.0 or higher)
- Android Studio / VS Code
- Firebase account
- Android Emulator or iOS Simulator

### Step 1: Clone the Repository
```bash
git clone <your-repository-url>
cd laza_ecommerce
```

### Step 2: Install Dependencies
```bash
flutter pub get
```

### Step 3: Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project named "Laza-Ecommerce"
3. Add an Android app:
   - Package name: `com.example.laza_ecommerce`
   - Download `google-services.json`
   - Place it in `android/app/` directory

4. Add an iOS app (optional):
   - Bundle ID: `com.example.lazaEcommerce`
   - Download `GoogleService-Info.plist`
   - Place it in `ios/Runner/` directory

5. Enable Authentication:
   - Go to Authentication → Sign-in method
   - Enable "Email/Password"

6. Create Firestore Database:
   - Go to Firestore Database
   - Create database in test mode
   - Collections will be created automatically by the app

### Step 4: Configure Android

Edit `android/app/build.gradle`:
```gradle
// At the bottom of the file
apply plugin: 'com.google.gms.google-services'
```

Edit `android/build.gradle`:
```gradle
buildscript {
    dependencies {
        classpath 'com.google.gms:google-services:4.4.0'
    }
}
```

### Step 5: Run the App
```bash
# For Android
flutter run

# For iOS (Mac only)
flutter run -d ios

# For specific device
flutter devices
flutter run -d <device-id>
```

## 🔥 Firebase Configuration

### Firestore Database Structure
```
📦 Firestore
├── 📁 users
│   └── {userId}
│       ├── email: string
│       └── createdAt: timestamp
│
├── 📁 carts
│   └── {userId}
│       └── 📁 items
│           └── {productId}
│               ├── productId: number
│               ├── title: string
│               ├── price: number
│               ├── image: string
│               └── quantity: number
│
└── 📁 favorites
    └── {userId}
        └── 📁 items
            └── {productId}
                ├── productId: number
                ├── title: string
                ├── price: number
                └── image: string
```

### Firestore Security Rules
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Users collection
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Carts collection
    match /carts/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Favorites collection
    match /favorites/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## 🌐 API Integration

**API Used:** Platzi Fake Store API  
**Base URL:** `https://api.escuelajs.co/api/v1`

### Endpoints Used:

- `GET /products` - Fetch all products
- `GET /products/{id}` - Fetch single product by ID

### Sample Response:
```json
{
  "id": 1,
  "title": "Product Name",
  "price": 99.99,
  "description": "Product description",
  "category": {
    "name": "Electronics"
  },
  "images": [
    "https://example.com/image.jpg"
  ]
}
```

## 🧪 Testing

### Manual Testing Checklist

- [ ] User signup with valid email
- [ ] User login with correct credentials
- [ ] Password reset email sent
- [ ] Browse all products
- [ ] Search products by name
- [ ] View product details
- [ ] Add product to cart
- [ ] Update cart quantity
- [ ] Remove item from cart
- [ ] Add product to favorites
- [ ] Remove from favorites
- [ ] Complete checkout
- [ ] View profile
- [ ] Logout

### Appium Tests

Two automated tests are required:

1. **Authentication Test** (`appium_tests/auth_test.py`):
   - Open app
   - Signup with new account
   - Login with credentials
   - Verify home screen appears

2. **Cart Test** (`appium_tests/cart_test.py`):
   - Open product detail
   - Add item to cart
   - Navigate to cart
   - Verify item exists in cart

**Run Tests:**
```bash
cd appium_tests
python auth_test.py
python cart_test.py
```

See `appium_tests/README.md` for detailed test setup instructions.


## 🐛 Troubleshooting

### Common Issues

**1. Firebase not connecting:**
```bash
flutter clean
flutter pub get
flutter run
```

**2. "google-services.json not found":**
- Verify file is in `android/app/` directory
- Make sure filename is exactly `google-services.json`

**3. Build fails:**
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter run
```

**4. Products not loading:**
- Check internet connection
- Verify API endpoint: `https://api.escuelajs.co/api/v1/products`
- Check console for error messages

**5. Login/Signup not working:**
- Verify Firebase Authentication is enabled
- Check Firestore security rules
- Ensure user has internet connection

## 📄 Additional Documentation

- `firebase_setup.md` - Detailed Firebase configuration guide
- `firestore.rules` - Firestore security rules
- `appium_tests/test_cases.md` - Appium test documentation
- `docs/test_summary.md` - Test results summary

## 👤 Author

**Name:** [Your Name]  
**Email:** [Your Email]  
**Student ID:** [Your ID]  
**Course:** Mobile App Development  
**Semester:** Fall 2025

## 📝 License

This project is created for educational purposes as part of the Mobile App Development course.

## 🙏 Acknowledgments

- UI Design inspiration: Laza E-commerce UI Kit (Figma)
- API: Platzi Fake Store API
- Backend: Firebase by Google
- Framework: Flutter by Google

## 📞 Support

For issues or questions:
1. Check the troubleshooting section above
2. Review Firebase setup documentation
3. Contact instructor or TA

---

**Last Updated:** December 26, 2025
