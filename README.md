# 💪 Super Fitness – Fitness & Workout App

<h3 align="center">Your Personal Fitness Companion Built with Flutter 🏋️</h3>

<p align="center">
  A fitness application designed to help users manage their workouts, track nutrition, monitor macros, and improve their fitness journey through a modern and interactive experience.
</p>

<p align="center">
  <b>Built with Flutter • Dart • BLoC • Clean Architecture</b>
</p>

---

## 📱 App Screenshots

Explore the application through the following screenshots:

<!-- Replace the image URLs with your actual GitHub screenshot links -->

<table>
  <tr>
    <td align="center">
      <b>Onboarding Screen</b><br/>
      <img src="https://github.com/super-fitness-app/super-fitness/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20165301.png" width="300" alt="Home Screen"/>
    </td>
    <td align="center">
      <b>Login Screen</b><br/>
      <img src="https://github.com/super-fitness-app/super-fitness/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20165344.png" width="300" alt="Workouts Screen"/>
    </td>
    <td align="center">
      <b>Sign up Screen</b><br/>
      <img src="https://github.com/super-fitness-app/super-fitness/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20165420.png" width="300" alt="Workout Details"/>
    </td>
  </tr>
  <tr>
    <td align="center">
      <b>Forget Password Screen </b><br/>
      <img src="https://github.com/super-fitness-app/super-fitness/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20165437.png" width="300" alt="Nutrition and Macros"/>
    </td>
    <td align="center">
      <b>AI Assistant</b><br/>
      <img src="https://github.com/super-fitness-app/super-fitness/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20165541.png" width="300" alt="AI Assistant"/>
    </td>
    <td align="center">
      <b>Home Screen </b><br/>
      <img src="https://github.com/super-fitness-app/super-fitness/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20165515.png" width="300" alt="AI Assistant"/>
    </td>
    <td align="center">
      <b>Profile Screen</b><br/>
      <img src="https://github.com/super-fitness-app/super-fitness/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20165604.png" width="300" alt="Profile Screen"/>
    </td>
  </tr>
</table>

---

## 📖 About The Project

**Super Fitness** is a fitness mobile application developed using Flutter and Dart.

The application aims to provide users with tools to support their fitness goals through workout management, nutrition tracking, and macro monitoring. It also includes an AI assistant feature to enhance the user experience.

The project focuses on scalable architecture, maintainable code, efficient state management, and smooth API integration.

## ✨ Features

- 🏋️ **Workouts:** Explore and manage workout activities.
- 📋 **Workout Details:** Access information about individual workouts.
- 🥗 **Nutrition Tracking:** Manage nutrition-related information.
- 📊 **Macro Tracking:** Track macronutrients to support fitness goals.
- 🤖 **AI Assistant:** Interact with an AI-powered assistant.
- 👤 **User Profile:** Access personal account information.
- 🔐 **Authentication:** Manage user authentication and access.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Framework | Flutter |
| Programming Language | Dart |
| State Management | BLoC / Cubit |
| Architecture | Clean Architecture |
| Design Principles | SOLID Principles |
| Design Patterns | Repository Pattern |
| Dependency Injection | GetIt, Injectable |
| Networking | Dio, Retrofit |
| Backend Communication | REST APIs |
| Version Control | Git & GitHub |
| Testing | Unit Testing |

## 🏗️ Project Architecture

The application follows **Clean Architecture**, separating responsibilities into independent layers to improve maintainability, scalability, and testability.

### 1. Presentation Layer

Responsible for displaying the UI and handling user interactions.

- Screens and reusable widgets.
- Cubits and states.
- UI state management.
- User interaction handling.

### 2. Domain Layer

Contains the core business logic.

- Entities.
- Use Cases.
- Repository Contracts.

### 3. Data Layer

Responsible for retrieving and managing application data.

- Data Sources.
- API Services.
- Data Models.
- Repository Implementations.
- JSON Serialization.

## 🔄 State Management

The application uses **BLoC and Cubit** to manage application states and separate business logic from the UI.

This provides:

- Predictable state management.
- Separation of concerns.
- Reusable business logic.
- Easier testing and maintenance.

## 🔌 API Integration

The application uses RESTful APIs to communicate with backend services.

Key technologies include:

- **Dio:** Handling HTTP requests and responses.
- **Retrofit:** Defining API service interfaces.
- **Repository Pattern:** Managing data operations.
- **JSON Serialization:** Converting API responses into Dart models.

## 💉 Dependency Injection

**GetIt and Injectable** are used to manage dependencies and configure dependency injection.

This helps reduce tight coupling and makes application components easier to maintain and test.

## 🧪 Testing

Unit testing is used to verify application business logic and improve code reliability.

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/super-fitness-app/super-fitness.git
```

**2. Navigate to the project directory**

```bash
cd super-fitness
```

**3. Install dependencies**

```bash
flutter pub get
```

**4. Generate required files**

```bash
dart run build_runner build --delete-conflicting-outputs
```

**5. Run the application**

```bash
flutter run
```

## 👨‍💻 My Contributions

As a Flutter Developer, my contributions included:

- Developing responsive and reusable Flutter UI components.
- Implementing features using BLoC and Cubit.
- Applying Clean Architecture and SOLID principles.
- Integrating REST APIs using Dio and Retrofit.
- Managing dependencies using GetIt and Injectable.
- Writing unit tests for application logic.
- Collaborating with team members using Git and GitHub.

## 👥 Team Members

- Ali Abdelwahab
- Hadi Heikal
- Amgad Ahmed
- Haneen Ehdaa

## 📂 Project Structure

```text
lib/
├── config/
│   ├── di/
│   ├── routes/
│   └── theme/
│
├── core/
│   ├── api/
│   ├── base/
│   ├── errors/
│   ├── utils/
│   └── ...
│
├── features/
│   ├── auth/
│   ├── workouts/
│   ├── macros/
│   ├── ai_assistant/
│   └── ...
│
└── main.dart
```

*Note: Update the project structure to match the actual repository folders.*

## 📌 Project Status

Developed as a collaborative Flutter application project.

---

<p align="center">
  <b>Made with ❤️ using Flutter & Dart</b>
</p>
