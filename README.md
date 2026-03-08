# Ombati Wits Chat App

A simple real-time chat application built with **Android (Kotlin)** and
**Firebase**.

The app allows users to: - Register an account - Log in securely - Send
and receive messages in real time

------------------------------------------------------------------------

## Features

-   User Registration
-   User Login
-   Real-time Messaging
-   RecyclerView Chat Interface
-   Firebase Authentication
-   Firebase Realtime Database

------------------------------------------------------------------------

## Tech Stack

-   Kotlin
-   Android SDK
-   Firebase Authentication
-   Firebase Realtime Database
-   RecyclerView
-   Android Studio

------------------------------------------------------------------------

## Project Structure

    app
     ├── manifests
     │   └── AndroidManifest.xml
     │
     ├── kotlin+java
     │   └── com.example.ombatiwits
     │       ├── activities
     │       │   ├── ChatActivity
     │       │   ├── LoginActivity
     │       │   ├── RegisterActivity
     │       │   └── MainActivity
     │       │
     │       ├── adapters
     │       │   └── MessageAdapter
     │       │
     │       └── models
     │           ├── Message
     │           └── User
     │
     └── res
         ├── layout
         ├── drawable
         └── values

------------------------------------------------------------------------

## Firebase Setup

1.  Create a Firebase project.
2.  Add an Android app using this package name:

```{=html}
<!-- -->
```
    com.example.ombatiwits

3.  Download:

```{=html}
<!-- -->
```
    google-services.json

4.  Place it inside:

```{=html}
<!-- -->
```
    app/google-services.json

------------------------------------------------------------------------

## Gradle Setup

### Project `build.gradle.kts`

    plugins {
        id("com.google.gms.google-services") version "4.4.4" apply false
    }

### App `build.gradle.kts`

    plugins {
        id("com.android.application")
        id("org.jetbrains.kotlin.android")
        id("com.google.gms.google-services")
    }

### Dependencies

    dependencies {

        implementation(platform("com.google.firebase:firebase-bom:34.10.0"))

        implementation("com.google.firebase:firebase-auth")
        implementation("com.google.firebase:firebase-database")
        implementation("com.google.firebase:firebase-analytics")

    }

------------------------------------------------------------------------

## Build the App

### Build APK (for testing)

In Android Studio:

    Build → Build Bundle(s) / APK(s) → Build APK(s)

Output location:

    app/build/outputs/apk/debug/app-debug.apk

------------------------------------------------------------------------

### Build App Bundle (Play Store)

    Build → Build Bundle(s) / APK(s) → Build App Bundle(s)

Output location:

    app/build/outputs/bundle/release/app-release.aab

------------------------------------------------------------------------

## Future Improvements

-   Online / Offline status
-   Typing indicator
-   Message timestamps
-   Profile pictures
-   Push notifications
-   Read receipts

------------------------------------------------------------------------

## Author

**Ombati**\
Android Chat Application Project
