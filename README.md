# vknder 🚀

> "Stuck? Need a buddy for your plans? vknder’s here to help you get going."

**vknder** is a Flutter-based social hangout and event planning application. It allows users to quickly discover, plan, and join outings with like-minded people. From quick coffee meetups to group events, vknder makes it easy to find your crowd and get the party started.

---

## ✨ Features

* **Seamless Onboarding**: Engaging animated introductory screens built with Lottie to welcome new users.
* **Secure Authentication**: Streamlined Phone Number login with OTP verification, powered by Firebase Authentication. Features auto-retrieval for Android devices.
* **User Profiles**: Quick profile creation capturing essential details (Name, Age, Gender, Location) to help curate localized event suggestions.
* **Event Discovery**: Browse upcoming events by category with real-time updates.
* **Capacity Management**: Displays minimum and maximum participant requirements for events, dynamically tracking the number of joined members to prevent overbooking.
* **Modern UI/UX**: Features a sleek glassmorphism-inspired design with a custom gradient theme (Purple & Pink) and beautiful typography using Google Fonts.

---

## 🛠️ Tech Stack

**Frontend:**
* **Framework:** Flutter
* **UI Components:** `google_fonts`, `lottie`, custom gradients, and responsive layouts.
* **State Management/Async:** Dart Streams and FutureBuilder for real-time UI updates.

**Backend (Firebase):**
* **Firebase Core**: Base integration for backend services.
* **Firebase Authentication**: Phone OTP based user sign-in.
* **Cloud Firestore**: NoSQL database for managing event data, categories, and participant lists.
* **Firebase Realtime Database**: Stores structured user profile information.
* **Firebase Cloud Messaging**: Push notifications for event updates and chats.

---

## 📁 Project Structure

* `lib/screens/landing_page.dart`: The initial onboarding carousel with Lottie animations.
* `lib/screens/login_page.dart`: Handles country-code selection, phone number input, and OTP verification.
* `lib/screens/give_info_page.dart`: Form for new users to set up their initial profile data.
* `lib/screens/splash_screen.dart`: App entry point that checks current authentication state to route the user appropriately.
* `lib/screens/home/events_in_category_page.dart`: Real-time list view of upcoming events filtered by category, including capacity logic and dynamic participant counts.

---

## 🚀 Getting Started

### Prerequisites

* [Flutter SDK](https://flutter.dev/docs/get-started/install)
* [Dart SDK](https://dart.dev/get-dart)
* A Firebase Project with Authentication (Phone), Firestore, and Realtime Database enabled.

### Installation

1.  **Clone the repository**
    ```bash
    git clone <repository-url>
    cd vknder
    ```

2.  **Install dependencies**
    ```bash
    flutter pub get
    ```

3.  **Firebase Setup**
    * Register your Android/iOS apps in your Firebase console.
    * Download the `google-services.json` (Android) and `GoogleService-Info.plist` (iOS) files and place them in their respective native directories.
    * *Note: Ensure Phone Authentication is enabled in your Firebase Auth providers.*

4.  **Run the App**
    ```bash
    flutter run
    ```

---

## 👨‍💻 Author

**Arpit Chaudhary**

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

---

## 📝 License

This project is open-source and available under the MIT License.
