# Fitness Tracking App

A comprehensive Flutter-based fitness tracking application that gamifies running and climbing activities with character progression, real-time tracking, and detailed analytics.

## Features

### 🏃‍♂️ Activity Tracking
- **Running Tracker**: Real-time GPS tracking with distance, pace, and calorie monitoring
- **Climbing Tracker**: Specialized tracking for climbing activities with elevation metrics
- **Marathon Mode**: Long-distance running support with milestone tracking
- **Audio Feedback**: Background music and audio cues during activities

### 👤 User Management
- **Authentication**: Email/password, Google Sign-In, and Facebook login
- **Profile Setup**: Personal details, fitness goals, and preferences
- **Password Recovery**: Secure forgot password with OTP verification

### 🎮 Gamification
- **Character System**: Multiple unlockable characters (Juno, Kaia, Ryker, Velza)
- **Character Variants**: Special character skins and elevator modes
- **Progress Visualization**: Character-based progress representation

### 📊 Analytics & History
- **Detailed Statistics**: Comprehensive activity metrics and trends
- **Interactive Charts**: Visual representation of performance data
- **Activity History**: Calendar-based activity browsing
- **Progress Tracking**: Goal setting and achievement monitoring

### 🎨 User Experience
- **Modern UI**: Clean, intuitive interface with dark/light theme support
- **Responsive Design**: Optimized for various screen sizes
- **Real-time Updates**: Live activity tracking and instant feedback
- **Offline Support**: Local data storage with cloud synchronization

## Tech Stack

### Frontend
- **Flutter**: Cross-platform mobile development framework
- **Dart**: Programming language
- **GetX**: State management and navigation
- **Flutter ScreenUtil**: Responsive UI design

### Backend & Services
- **Firebase**: Authentication, cloud storage, and real-time database
- **Google Services**: Maps, location, and sign-in integration
- **Facebook SDK**: Social authentication

### Key Dependencies
- **Location Services**: `geolocator`, `permission_handler`
- **Charts**: `fl_chart` for data visualization
- **Audio**: `audioplayers` for background music
- **Sensors**: `pedometer` for step counting
- **UI Components**: `percent_indicator`, `flutter_otp_text_field`

## Project Structure

```
lib/
├── core/                    # Core functionality
│   ├── bindings/           # Dependency injection
│   ├── common/             # Shared widgets and styles
│   ├── models/             # Data models
│   ├── services/           # Business logic services
│   └── utils/              # Utilities and constants
├── features/               # Feature modules
│   ├── auth/              # Authentication flows
│   ├── home/              # Dashboard and main screen
│   ├── profile/           # User profile management
│   ├── marathon/          # Running activities
│   ├── onclimb/           # Climbing activities
│   ├── details/           # Statistics and analytics
│   └── view_history/      # Activity history
└── routes/                # App navigation
```

## Getting Started

### Prerequisites
- Flutter SDK (^3.7.2)
- Dart SDK
- Android Studio / VS Code
- Firebase project setup

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Tracking-Apps-main
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Firebase Setup**
   - Create a Firebase project
   - Add your `google-services.json` (Android) and `GoogleService-Info.plist` (iOS)
   - Configure Firebase Authentication and Firestore

4. **Run the app**
   ```bash
   flutter run
   ```

### Configuration

1. **Permissions**: The app requires location, camera, and storage permissions
2. **API Keys**: Configure Google Maps API key for location services
3. **Firebase**: Set up authentication providers (Google, Facebook)

## Features Overview

### Authentication Flow
- Welcome screen with app introduction
- Sign up/Sign in with email or social providers
- Profile setup with personal details
- Password recovery with OTP verification

### Main Dashboard
- Personalized welcome message
- Quick stats overview (steps, calories, distance)
- Recent activity snapshot
- Character preview with progression
- Quick navigation to key features

### Activity Tracking
- Real-time GPS tracking
- Audio feedback and background music
- Live statistics display
- Activity pause/resume functionality
- Automatic activity detection

### Analytics
- Interactive charts and graphs
- Calendar-based activity history
- Performance trends and insights
- Goal tracking and achievements

## Platform Support

- ✅ Android
- ✅ iOS
- ✅ Web
- ✅ Windows
- ✅ macOS
- ✅ Linux

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is private and not published to pub.dev.

## Support

For support and questions, please refer to the project documentation or contact the development team.