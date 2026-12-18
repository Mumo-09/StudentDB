# StudentDB 📚

A native Android application built with Java and SQLite for managing student records. This app allows users to perform full CRUD (Create, Read, Update, Delete) operations on student information stored in a local SQLite database.

## 🚀 Features

- **Add Student**: Insert new student records with details like Name, Course, and Academic Year.
- **View Students**: Display a real-time list of all students stored in the database.
- **Update Student**: Tap any student record to populate input fields, edit details, and save updates.
- **Delete Student**: Remove selected student records from the database.
- **Input Validation**: Ensures all fields are filled and year input is within valid bounds (Years 1–4).
- **Clear Fields**: Quickly reset inputs and selections.

## 🛠️ Tech Stack & Tools

- **Language**: Java
- **Database**: SQLite (`SQLiteOpenHelper`)
- **UI Architecture**: Android XML Layouts & Views (`ListView`, `EditText`, `Button`)
- **Target SDK**: Android 35 (Android 15)
- **Min SDK**: Android 24 (Android 7.0)
- **Build System**: Gradle (Kotlin DSL)

## 📁 Project Structure

```text
StudentDB/
├── app/
│   └── src/
│       └── main/
│           ├── java/com/example/studentdb/
│           │   ├── MainActivity.java     # Main Activity UI logic & event handlers
│           │   ├── DatabaseHelper.java   # SQLite Database helper (CRUD operations)
│           │   └── Student.java          # Student Data Model
│           └── res/
│               └── layout/
│                   └── activity_main.xml # App Layout UI definition
├── build.gradle.kts                      # Root Gradle build configuration
└── settings.gradle.kts                   # Settings configuration
```

## 💻 Getting Started

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (Ladybug or newer recommended)
- JDK 17 or higher
- Android SDK 35 installed

### Setup & Run

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Mumo-09/StudentDB.git
   cd StudentDB
   ```

2. **Open in Android Studio**
   - Launch Android Studio.
   - Select **Open an existing project** and choose the `StudentDB` folder.

3. **Build & Run**
   - Allow Gradle to sync dependencies.
   - Select an emulator or connected Android device.
   - Click **Run (Shift + F10)**.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
