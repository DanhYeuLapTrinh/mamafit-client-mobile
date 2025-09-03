# 🤰 MamaFit - Maternity Dress Design & Fitting Mobile App

**MamaFit** is a comprehensive React Native mobile application designed specifically for pregnant women, offering personalized maternity dress design, pregnancy tracking, appointment booking, and real-time consultation services. Built with Expo and modern React Native technologies, the app provides a seamless experience for expectant mothers to track their pregnancy journey and order custom-fitted maternity wear.

## 📱 Key Features

### 🏠 Home & Navigation
- **Tab-based Navigation**: Home, Diary, Notifications, Profile
- **Modern UI**: Built with NativeWind (Tailwind CSS for React Native)
- **Dark/Light Theme**: Automatic theme switching support

### 📖 Pregnancy Diary & Tracking
- **Comprehensive Body Measurements**: Track 14+ body measurements including bust, waist, hip, neck, coat, chest, shoulder width, stomach, thigh, leg length, dress length, and sleeve length
- **Weekly Pregnancy Progress**: Monitor gestational age from 1-42 weeks
- **Weight Tracking**: Record and visualize weight changes throughout pregnancy
- **Measurement History**: View historical data and track body changes over time
- **Data Visualization**: Charts and graphs to visualize pregnancy progression
- **Measurement Validation**: Built-in validation for realistic measurement ranges

### 👗 Custom Maternity Dress Design
- **Three Order Types**:
  - **Preset Dresses**: Choose from pre-designed maternity dresses
  - **Design Requests**: Submit custom design requirements with images and descriptions
  - **Ready-to-Buy**: Purchase existing maternity dresses
- **Dress Customization**: Select fabrics, patterns, colors, and styling options
- **Add-on Services**: Embroidery, rhinestones, lace, beads, pattern printing, personal tags
- **Size Recommendations**: AI-powered size suggestions based on body measurements
- **Order Tracking**: Real-time order status updates with milestone tracking

### 📅 Appointment Booking System
- **Branch Selection**: Choose from multiple fitting locations with Google Maps integration
- **Available Time Slots**: Real-time availability checking
- **Booking Management**: Schedule, reschedule, or cancel appointments
- **Appointment History**: Track past and upcoming appointments
- **Location Services**: GPS integration for branch directions

### 💬 Real-time Chat & Consultation
- **SignalR Integration**: Real-time messaging with designers and support staff
- **Multi-media Support**: Send text messages, images, and design references
- **Design Consultation**: Direct communication with designers for custom orders
- **Order Updates**: Receive real-time notifications about order progress
- **Chat History**: Persistent conversation history

### 🛒 E-commerce Features
- **Shopping Cart**: Add multiple items and manage quantities
- **Order Management**: Track orders from creation to delivery
- **Payment Integration**: QR code payments and multiple payment methods
- **Vouchers & Discounts**: Apply promotional codes and discounts
- **Shipping Integration**: GHTK delivery service integration
- **Order Reviews**: Rate and review completed orders

### 🔔 Notifications & Alerts
- **Push Notifications**: Real-time updates using Expo Notifications
- **Order Status Updates**: Automatic notifications for order milestones
- **Appointment Reminders**: Timely reminders for upcoming appointments
- **Chat Messages**: Instant notifications for new messages

### 👤 User Management & Authentication
- **Google Sign-in**: Secure authentication using Google OAuth
- **Firebase Integration**: User management and cloud storage
- **Profile Management**: Update personal information and preferences
- **Address Management**: Save multiple delivery addresses
- **Secure Storage**: Encrypted local storage for sensitive data

### 🎫 Support & Warranty
- **Ticket System**: Create and track support tickets
- **Warranty Requests**: Manage product warranties and repairs
- **Feedback System**: Rate and review services
- **Order History**: Complete transaction history

## 🛠 Technology Stack

### Frontend Framework
- **React Native**: 0.79.5 - Cross-platform mobile development
- **Expo**: 53.0.22 - Development platform and tools
- **Expo Router**: 5.1.5 - File-based navigation system
- **TypeScript**: 5.8.3 - Type-safe JavaScript

### UI & Styling
- **NativeWind**: 4.1.23 - Tailwind CSS for React Native
- **React Native Reanimated**: 3.17.4 - Advanced animations
- **Lucide React Native**: 0.542.0 - Modern icon library
- **React Native SVG**: 15.11.2 - SVG support
- **Expo Linear Gradient**: 14.1.5 - Gradient backgrounds

### State Management & Data Fetching
- **Redux Toolkit**: 2.8.0 - Predictable state container
- **TanStack React Query**: 5.75.5 - Server state management
- **React Hook Form**: 7.56.4 - Form handling and validation
- **Zod**: 3.25.20 - Schema validation

### Backend Integration
- **Axios**: 1.9.0 - HTTP client for API requests
- **SignalR**: 8.0.7 - Real-time communication
- **Firebase**: 22.2.1 - Authentication and cloud storage
- **Google Sign-in**: 14.0.1 - OAuth authentication

### Native Features
- **Expo Image Picker**: 16.1.4 - Camera and gallery access
- **Expo Location**: 18.1.6 - GPS and location services
- **Expo Notifications**: 0.31.4 - Push notifications
- **React Native Maps**: 1.20.1 - Google Maps integration
- **Expo Secure Store**: 14.2.4 - Encrypted local storage

### Development Tools
- **ESLint**: 9.25.0 - Code linting
- **Prettier**: 3.5.3 - Code formatting
- **Expo Dev Client**: 5.2.4 - Development builds

## 📋 Prerequisites

Before running this project, make sure you have the following installed:

- **Node.js**: 18.x or later
- **npm** or **yarn**: Package manager
- **Expo CLI**: `npm install -g @expo/cli`
- **Android Studio** (for Android development)
- **Xcode** (for iOS development, macOS only)
- **Git**: Version control

> **⚠️ Important**: This project uses custom native modules and cannot run on Expo Go. You must use a development build by running `npx expo prebuild` first.

### Environment Setup

Create a `.env` file in the root directory with the following variables:

```env
# Google Services
EXPO_PUBLIC_GCP_WEB_CLIENT_ID=your_google_client_id
GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# Firebase Configuration
EXPO_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
EXPO_PUBLIC_FIREBASE_PROJECT_ID=your_firebase_project_id
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
EXPO_PUBLIC_FIREBASE_APP_ID=your_firebase_app_id

# API Configuration
EXPO_PUBLIC_API_BASE_URL=your_backend_api_url
```

## 🚀 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd mamafit-client-mobile
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Google Services**
   - Place your `google-services.json` file in the root directory
   - Update the Google client ID in your `.env` file

4. **Prebuild the project** (Required for native modules)
   ```bash
   npx expo prebuild
   ```
   
   This generates the native iOS and Android directories with all the necessary native configurations.

5. **Run on specific platforms**
   ```bash
   # Android (requires Android Studio and emulator/device)
   npm run android
   # or
   npx expo run:android
   
   # iOS (requires Xcode and simulator/device, macOS only)
   npm run ios
   # or
   npx expo run:ios
   
   # Web (limited functionality due to native modules)
   npm run web
   # or
   npx expo start --web
   ```

6. **Start the development server** (after initial build)
   ```bash
   npm start
   # or
   npx expo start --dev-client
   ```

## 📱 Development

### Available Scripts

- `npm start` - Start the Expo development server (use `--dev-client` flag for development builds)
- `npm run android` - Build and run on Android device/emulator (requires prebuild)
- `npm run ios` - Build and run on iOS device/simulator (requires prebuild)
- `npm run web` - Run on web browser (limited functionality)
- `npm run lint` - Run ESLint for code quality
- `npm run format` - Format code with Prettier

### Development Workflow

1. **Initial Setup**: Run `npx expo prebuild` once to generate native directories
2. **Development**: Use `npx expo run:android` or `npx expo run:ios` to build and run
3. **Code Changes**: Most JavaScript/TypeScript changes will hot reload automatically
4. **Native Changes**: Requires rebuilding with `npx expo run:android/ios`

### Project Structure

```
mamafit-client-mobile/
├── app/                    # File-based routing (Expo Router)
│   ├── (tabs)/            # Tab-based navigation screens
│   ├── auth.tsx           # Authentication screen
│   ├── cart.tsx           # Shopping cart
│   ├── chat/              # Chat functionality
│   ├── design/            # Dress design features
│   ├── order/             # Order management
│   ├── payment/           # Payment processing
│   ├── product/           # Product details
│   ├── search.tsx         # Search functionality
│   ├── setting/           # App settings
│   └── ticket/            # Support tickets
├── components/            # Reusable UI components
│   ├── providers/         # Context providers
│   ├── toast/             # Notification components
│   └── ui/                # Base UI components
├── features/              # Feature-specific code
│   ├── appointment/       # Appointment booking
│   ├── auth/              # Authentication
│   ├── cart/              # Shopping cart
│   ├── chat/              # Real-time messaging
│   ├── diary/             # Pregnancy tracking
│   ├── dress/             # Dress catalog
│   ├── order/             # Order management
│   └── user/              # User management
├── hooks/                 # Custom React hooks
├── lib/                   # Utility functions and constants
├── services/              # API service layer
├── types/                 # TypeScript type definitions
└── assets/                # Static assets (images, fonts, icons)
```

### Key Architecture Patterns

- **Feature-based Organization**: Code organized by business features
- **Custom Hooks**: Reusable logic encapsulated in hooks
- **Service Layer**: Centralized API communication
- **Type Safety**: Full TypeScript integration
- **Component Composition**: Modular and reusable components

## 🔧 Configuration

### App Configuration (`app.config.js`)
- App name, version, and metadata
- Platform-specific settings (iOS/Android)
- Plugin configurations
- Deep linking setup
- Push notification configuration

### Build Configuration (`eas.json`)
- Expo Application Services (EAS) build profiles
- Development and production builds
- Platform-specific build settings

## 📚 API Integration

The app integrates with various backend services:

- **Authentication Service**: User login, registration, and token management
- **Diary Service**: Pregnancy tracking and measurement storage
- **Dress Service**: Product catalog and customization options
- **Order Service**: Order processing and tracking
- **Chat Service**: Real-time messaging via SignalR
- **Appointment Service**: Booking and scheduling system
- **Notification Service**: Push notification management

## 🔐 Security Features

- **Secure Authentication**: Firebase Auth with Google OAuth
- **Encrypted Storage**: Sensitive data stored securely
- **API Security**: Token-based authentication
- **Input Validation**: Comprehensive form validation with Zod
- **Deep Link Protection**: Secure app navigation

## 📊 Performance Optimizations

- **Lazy Loading**: Code splitting and dynamic imports
- **Image Optimization**: Expo Image with caching
- **Query Optimization**: React Query for efficient data fetching
- **Native Performance**: React Native Reanimated for smooth animations
- **Bundle Optimization**: Metro bundler configuration

## 🧪 Testing & Quality

- **ESLint**: Code quality and consistency
- **Prettier**: Automatic code formatting
- **TypeScript**: Compile-time error checking
- **React Query DevTools**: API debugging tools

## 📦 Build & Deployment

### Development Build
```bash
npx expo build:android --type apk
npx expo build:ios --type simulator
```

### Production Build
```bash
# Using EAS Build
npx eas build --platform android
npx eas build --platform ios
```

### Over-the-Air Updates
```bash
npx eas update --branch production
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit your changes: `git commit -am 'Add new feature'`
4. Push to the branch: `git push origin feature/new-feature`
5. Submit a pull request

### Development Guidelines

- Follow TypeScript best practices
- Use conventional commit messages
- Ensure code passes ESLint checks
- Test on both iOS and Android platforms
- Update documentation for new features

## 🐛 Troubleshooting

### Common Issues

1. **"This app is only supported in Expo Go"**: This project requires a development build, not Expo Go
2. **Metro bundler issues**: Clear cache with `npx expo start --clear`
3. **Android build errors**: Ensure Android SDK is properly configured and run `npx expo prebuild --clean`
4. **iOS build errors**: Check Xcode version compatibility and run `npx expo prebuild --clean`
5. **Firebase configuration**: Verify google-services.json placement
6. **Environment variables**: Ensure .env file is properly configured
7. **Native module errors**: Run `npx expo prebuild --clean` to regenerate native directories

### Debug Tools

- **Expo DevTools**: Built-in debugging interface
- **React Native Debugger**: Advanced debugging capabilities
- **Flipper**: Mobile app debugging platform
- **Firebase Console**: Backend service monitoring

## 📄 License

This project is proprietary software developed for MamaFit. All rights reserved.

---

**MamaFit** - Empowering expectant mothers with personalized maternity wear and comprehensive pregnancy tracking. Built with ❤️ using React Native and Expo.
