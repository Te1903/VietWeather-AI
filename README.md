# 🌦️ VietWeather AI – Intelligent Weather Forecasting

<p align="center">
  <strong>A weather forecasting application combining Flutter mobile development, weather data integration, and AI-based time-series prediction.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Mobile%20Development-02569B?logo=flutter" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-Programming%20Language-0175C2?logo=dart" alt="Dart" />
  <img src="https://img.shields.io/badge/AI-GRU%20Forecasting-orange" alt="GRU forecasting" />
  <img src="https://img.shields.io/badge/Project-Academic-success" alt="Academic project" />
</p>

---

## 📌 Overview

**VietWeather AI** is an academic project that explores the development of a weather forecasting application for users in Vietnam. It combines a mobile interface, weather data integration, and deep-learning-based time-series forecasting.

The application is designed to make weather information easier to access and understand through a clear dashboard, forecast views, and temperature visualizations.

> **Project status:** Features described below represent the project scope. Update this section as each feature is completed and integrated.

## ✨ Key Features

- **Weather Dashboard:** Present current weather conditions and essential weather indicators.
- **Weather Forecast:** Display forecast information in an accessible interface.
- **Hourly Forecast:** Show weather changes throughout the day.
- **Temperature Visualization:** Present temperature trends using charts.
- **Location Management:** Support weather information for selected locations.
- **AI-based Prediction:** Explore temperature forecasting using a GRU time-series model.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform mobile application development |
| Dart | Mobile application programming language |
| Open-Meteo API | Weather data source |
| Python | Data processing and AI model development |
| TensorFlow / Keras | Deep-learning model implementation |
| GRU | Time-series temperature forecasting |
| Git & GitHub | Version control and team collaboration |

*Adjust this list to match the technologies and services actually integrated in the final implementation.*

## 📱 Application Screenshots

Add screenshots captured from the running application. Store the image files in a `screenshots/` directory at the repository root, then update the paths below.

| Weather Dashboard | Hourly Forecast |
|---|---|
| ![Weather dashboard](screenshots/weather-dashboard.png) | ![Hourly forecast](screenshots/hourly-forecast.png) |

| Temperature Chart | Settings |
|---|---|
| ![Temperature chart](screenshots/temperature-chart.png) | ![Settings](screenshots/settings.png) |

## 🧠 AI Forecasting Approach

The project explores **Gated Recurrent Unit (GRU)** networks for temperature prediction.

GRU is a recurrent neural network architecture designed to learn temporal dependencies in sequential data. A typical forecasting workflow includes:

1. Collect historical weather data.
2. Clean and preprocess the time-series dataset.
3. Prepare input sequences for model training.
4. Train and validate the GRU forecasting model.
5. Evaluate model performance using:
   - **MAE** – Mean Absolute Error
   - **MSE** – Mean Squared Error
   - **RMSE** – Root Mean Squared Error
6. Make prediction results available to the application through the project's integration layer.

*Add the actual dataset period, input features, model configuration, and measured evaluation results when they are finalized. Do not report metrics that have not been measured.*

## 👨‍💻 My Responsibilities

**Role: Flutter Mobile Application Developer**

My contribution focuses on the mobile application, including:

- Developing the mobile user interface with Flutter and Dart.
- Translating UI designs into Flutter widgets.
- Building weather dashboard and forecast presentation screens.
- Implementing screen layouts and navigation.
- Improving UI consistency and user experience.
- Collaborating with team members on application and service integration.

*This section describes the Flutter contribution; it does not claim ownership of backend or AI model work completed by other team members.*

## 🚀 Getting Started

### Prerequisites

Install the following tools before running the application:

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- Dart SDK (included with Flutter)
- [Android Studio](https://developer.android.com/studio) or [Visual Studio Code](https://code.visualstudio.com/)
- Android Emulator or a physical Android device

### 1. Clone the repository

```bash
git clone https://github.com/Te1903/VietWeather-AI.git
```

### 2. Navigate to the Flutter application

```bash
cd VietWeather-AI/Fe
```

### 3. Install dependencies

```bash
flutter pub get
```

### 4. Check available devices

```bash
flutter devices
```

### 5. Run the application

```bash
flutter run
```

## 📂 Project Structure

The repository contains the Flutter application in the `Fe/` directory. The following is a simplified overview; update it if the repository structure changes.

```text
VietWeather-AI/
├── Fe/
│   ├── android/
│   ├── assets/
│   ├── lib/
│   │   └── main.dart
│   ├── test/
│   ├── web/
│   ├── pubspec.yaml
│   └── README.md
├── screenshots/
└── README.md
```

## 🎯 Project Goals

- Build an accessible and user-friendly weather forecasting application.
- Apply Flutter to cross-platform mobile development.
- Explore deep-learning techniques for weather time-series prediction.
- Integrate weather data into a practical mobile application.
- Strengthen software engineering, collaboration, and version-control skills.

## 👥 Development Team

VietWeather AI is an academic team project.

**My contribution:** Flutter Mobile Application Development.

Add the names and responsibilities of other team members here if the team has agreed to publish them.

## 📄 License

This project was developed for educational and academic purposes. Unless a separate license file is added to this repository, all rights remain with the respective authors.

---

<p align="center">
  <strong>VietWeather AI</strong><br />
  Intelligent Weather Forecasting for Vietnam 🌦️
</p>
