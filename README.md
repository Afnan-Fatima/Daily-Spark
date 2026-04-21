# Daily-Spark
# DailySpark ⚡

**DailySpark** is a comprehensive lifestyle, health, and productivity tracking Android application designed to help users ignite their daily routines. Built natively with Java, DailySpark combines habit tracking, diet planning, and goal monitoring into one seamless and engaging experience.

## ✨ Features

- **Personalized Onboarding**: A tailored introductory experience that configures the app based on user age, gender, height, and weight to establish accurate fitness and health goals.
- **User Accounts**: Secure login and account creation system to keep user data personalized and safe.
- **Daily Checklist**: Track your daily tasks and routines to stay on top of your habits.
- **Custom Diet Plans**: View and manage daily diet plans directly from the app.
- **Progress Tracking**: Visualize your journey with custom UI elements like the interactive `SemiCircleProgressView`.
- **Smart Scheduling & Alarms**: Never miss a meal or a workout. Robust background alarm scheduling using `AlarmManager` and `BootReceiver` ensures notifications fire reliably, even after device reboots.
- **Engaging UI/UX**: Custom intro sliders, smooth transitions, and dedicated summary dashboards.

## 🛠️ Tech Stack

- **Language**: Java
- **Platform**: Android
- **UI Architecture**: XML Layouts, Custom Views (`SemiCircleProgressView`), ViewPager for Sliders.
- **Background Tasks**: `AlarmManager`, `BroadcastReceiver` (`AlarmReceiver`, `BootReceiver`), `NotificationHelper`.

## 🚀 Getting Started

### Prerequisites
- Android Studio (latest version recommended)
- Android SDK (Check your `build.gradle` for the exact `compileSdk` and `minSdk` versions)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/DailySpark.git
   ```
2. Open the project in **Android Studio**.
3. Let Gradle sync and build the project to resolve dependencies.
4. Run the app on an Android emulator or a physical device.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

