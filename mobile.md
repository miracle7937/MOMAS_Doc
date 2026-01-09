# Momas Pay

A comprehensive mobile payment and bill vending application built with Flutter. Momas Pay enables users to purchase airtime, data bundles, cable TV subscriptions, and generate electricity meter tokens seamlessly from their mobile devices.

## 📱 Overview

Momas Pay is a mobile vending application designed to simplify bill payments and utility purchases in Nigeria. The app supports multiple payment methods including wallet payments and integration with payment gateways like Paystack, Flutterwave, and Remita.

## ✨ Features

### 🔐 Authentication & Security
- User registration and login
- Email verification with OTP
- Password reset functionality
- Biometric authentication (fingerprint/Face ID)
- Secure session management

### 💳 Bill Payments
- **Airtime Top-up**: Purchase airtime for all major Nigerian networks (MTN, Airtel, Glo, 9mobile)
- **Data Bundles**: Buy data plans for mobile networks
- **Cable TV Subscriptions**: Pay for DSTV, GOTV, and Startimes subscriptions
- **Electricity Meter Tokens**: Generate and purchase prepaid electricity tokens

### 💰 Wallet Management
- Wallet balance tracking
- Wallet top-up functionality
- Transaction history
- Payment methods integration

### 🏠 Estate Management
- Estate selection and management
- Meter number registration
- Estate-specific services
- Admin fee payment tracking

### 📊 Analytics & Reports
- Transaction metrics
- Usage statistics
- Visual analytics with charts

### 🔑 Token Management
- Generate access tokens
- Token verification
- Reprint token functionality
- Token history

### 🎯 Additional Features
- Service ratings and reviews
- Search functionality for transactions
- Support center
- Transaction reprint
- MOMAS payment integration
- Arrears tracking

## 🛠️ Tech Stack

### Framework & Language
- **Flutter**: Cross-platform mobile development
- **Dart**: Programming language (SDK >=3.4.3 <4.0.0)

### State Management
- **flutter_bloc**: BLoC pattern for state management
- **equatable**: Value equality for immutable objects

### Key Dependencies
- **http**: HTTP client for API requests
- **shared_preferences**: Local data persistence
- **local_auth**: Biometric authentication
- **webview_flutter**: WebView integration for payment gateways
- **lottie**: Animations
- **fl_chart**: Charts and graphs
- **screenshot**: Screenshot capabilities
- **share_plus**: Share functionality
- **url_launcher**: Launch external URLs
- **shimmer**: Loading placeholders
- **flutter_spinkit**: Loading indicators
- **jiffy**: Date and time formatting
- **intl**: Internationalization

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Flutter SDK (>=3.4.3)
- Dart SDK
- Android Studio / Xcode (for mobile development)
- Git

## 🚀 Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd momas_pay
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Android**
   - Ensure you have `key.properties` file in the `android/` directory
   - Configure signing keys in `android/app/build.gradle`

4. **Configure iOS** (if developing for iOS)
   - Run `pod install` in the `ios/` directory
   - Configure signing in Xcode

5. **Run the application**
   ```bash
   flutter run
   ```

### Build Configuration

#### Android
- Minimum SDK version: As specified in `android/app/build.gradle`
- Target SDK version: As specified in `android/app/build.gradle`
- Signing key: Configure in `android/key.properties`

#### iOS
- Minimum iOS version: As specified in `ios/Podfile`
- Signing: Configure in Xcode

## 📁 Project Structure

```
lib/
├── bloc/              # BLoC state management files
│   ├── login_bloc/
│   ├── registeration_bloc/
│   ├── setting_bloc/
│   └── ...
├── domain/            # Business logic and data models
│   ├── data/
│   │   ├── request/   # API request models
│   │   └── response/  # API response models
│   ├── repository/    # Data repositories
│   └── service/       # Business services
├── screens/           # UI screens
│   ├── auth/          # Authentication screens
│   ├── dashboard/     # Main dashboard
│   ├── bills_payment/ # Bill payment screens
│   ├── generate_token/# Token generation
│   ├── profile/       # Profile and settings
│   └── ...
├── reuseable/         # Reusable widgets
├── utils/             # Utility functions and helpers
└── main.dart          # Application entry point

assets/
├── fonts/             # Custom fonts (Effra family)
└── *.png              # App icons and images
```

## 🔧 Configuration

### API Configuration
Update API endpoints in the repository files under `lib/domain/repository/`.

### Payment Gateways
Configure payment gateway credentials:
- Paystack
- Flutterwave
- Remita

### Biometric Authentication
Biometric authentication is handled using the `local_auth` package. Ensure proper permissions are set in:
- `android/app/src/main/AndroidManifest.xml`
- `ios/Runner/Info.plist`

## 🎨 Customization

### Themes
The app uses a custom theme defined in `lib/utils/theme.dart`. Modify `ThemeConfig.buildCustomTheme()` to customize colors, fonts, and styles.

### Fonts
Custom fonts (Effra family) are located in `assets/fonts/` and configured in `pubspec.yaml`.

### Icons
App icons are configured using `icons_launcher` package. The source image is `assets/logo-color.png`.

## 📱 Supported Platforms

- ✅ Android
- ✅ iOS
- ⚠️ Web (basic support)
- ⚠️ Desktop (Linux, macOS, Windows - basic support)

## 🔒 Security Considerations

- Sensitive data is stored using `shared_preferences`
- Biometric authentication for secure login
- API requests should use HTTPS
- Store API keys securely (not in version control)

## 🧪 Testing

Run tests using:
```bash
flutter test
```

## 📦 Building for Production

### Android
```bash
flutter build apk --release
# or
flutter build appbundle --release
```

### iOS
```bash
flutter build ios --release
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is private and not published to pub.dev.

## 📞 Support

For support, contact the development team or use the in-app support feature.

## 🔄 Version History

- **v1.0.0+3** - Current version

## 📝 Notes

- This application requires network connectivity for most features
- Users need to register and verify their accounts before making payments
- Some features may require estate selection and meter number registration
- Ensure proper API configuration before deployment

---

Built with ❤️ using Flutter
