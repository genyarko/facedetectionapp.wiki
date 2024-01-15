Welcome to the Face Detection App wiki!

Link to the source code: https://github.com/genyarko/facedetectionapp/tree/master

**#Face Detection app by Merolav Technologies**

**## Overview**

Welcome to the wiki page of Face app by Merolav Technologies.. This page provides detailed information about the project, its structure, and key components. Please refer to the sections below for a comprehensive understanding.

**## Table of Contents**

- [Introduction](#introduction)
- [Dependencies](#dependencies)
- [Project Structure](#project-structure)
- [How to Use](#how-to-use)
  - [Setting Up Permissions](#setting-up-permissions)
  - [Camera and Image Capture](#camera-and-image-capture)
  - [Live Object Detection](#live-object-detection)
  - [Automatic Search](#automatic-search)
- [Code Contributions](#code-contributions)
- [Issues](#issues)
- [License](#license)

**## Introduction**
The Face Detection App by Merolav Technologies is a cutting-edge mobile application designed to harness the power of facial recognition, live labeling and object detection. Developed by the Merolav Technologies team, this app seamlessly integrates advanced features to provide users with an intuitive and engaging experience.

**## Dependencies**

The Face Detection App by Merolav Technologies leverages various libraries, frameworks, and services to deliver advanced facial recognition and object detection capabilities. Below are the key dependencies used in the project:

**### Android Dependencies**

- **AppCompat:**  
  Implementation of the AndroidX library to provide backward-compatible functionality for modern UI features.

```gradle
implementation 'androidx.appcompat:appcompat:1.4.0'
```

- **Material Design Components:**  
  Library for implementing material design components and patterns in the app's UI.

```gradle
implementation 'com.google.android.material:material:1.5.0'
```

- **ConstraintLayout:**  
  Layout manager for Android that allows developers to create complex UIs with a flat view hierarchy.

```gradle
implementation 'androidx.constraintlayout:constraintlayout:2.1.3'
```

- **Lifecycle LiveData & ViewModel:**  
  Architecture components for managing UI-related data lifecycle-aware.

```gradle
implementation 'androidx.lifecycle:lifecycle-livedata-ktx:2.4.0'
implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.4.0'
```

- **Navigation Components:**  
  AndroidX library for handling navigation between UI components.

```gradle
implementation 'androidx.navigation:navigation-fragment:2.3.5'
implementation 'androidx.navigation:navigation-ui:2.3.5'
```

### CameraX Dependencies

- **CameraX:**  
  Android Jetpack library that provides an easy-to-use camera API.

```gradle
implementation 'androidx.camera:camera-view:1.0.0-alpha36'
implementation 'androidx.camera:camera-core:1.1.0-alpha03'
implementation 'androidx.camera:camera-camera2:1.1.0-alpha03'
implementation 'androidx.camera:camera-lifecycle:1.1.0-alpha03'
implementation 'androidx.camera:camera-video:1.1.0-alpha03'
implementation 'androidx.camera:camera-extensions:1.0.0-alpha36'
```

### Firebase Dependencies

- **Firebase Auth, Database, Storage, ML Vision:**  
  Firebase services for authentication, real-time database, cloud storage, and machine learning vision capabilities.

```gradle
implementation 'com.google.firebase:firebase-auth:23.0.0'
implementation 'com.google.firebase:firebase-database:23.0.0'
implementation 'com.google.firebase:firebase-storage:23.0.0'
implementation 'com.google.firebase:firebase-ml-vision:26.8.0'
```

### ML Kit Dependencies

- **ML Kit Object Detection and Image Labeling:**  
  Google's ML Kit library for implementing object detection and image labeling.

```gradle
implementation 'com.google.mlkit:object-detection:17.0.0'
implementation 'com.google.mlkit:image-labeling:17.0.7'
```

### Other Dependencies

- **Google Guava:**  
  A set of core libraries for Java programming, providing immutable collections, caching, functional programming support, and more.

```gradle
implementation 'com.google.guava:guava:30.1-android'
```

These dependencies collectively empower the Face Detection App to deliver a robust and feature-rich experience for users. Developers are encouraged to stay informed about updates to these libraries and frameworks for continued improvement and enhanced capabilities in future releases.

**## Project Structure**
The app is organized into several components, ensuring a modular and maintainable codebase. Key components include:

Face and Text Ai Fragment: Manages the home screen, camera setup, and image capture functionality.

Label and Detection Fragment: Implements live object detection using the CameraX API and provides automatic labeling of detected objects.

Object Detection Fragment: Integrates face detection and pose detection features.

Utils: Contains utility classes for image processing, text recognition, and other shared functionalities.

Adapters: Manages RecyclerView adapters for displaying search results.

**How to Use**
Setting Up Permissions
Before using the Face Detection App, make sure to grant the necessary permissions:

Camera Permission
External Storage Read/Write Permission
Camera and Image Capture
Users can take photos using the camera or choose images from the gallery for text and face recognition.

Live Object Detection
Label and Detection fragment utilizes the CameraX API for live object detection, providing real-time information about detected objects.

Automatic Search
The app automatically triggers searches based on recognized objects, enhancing user engagement and providing valuable information.

Code Contributions
We welcome contributions to the Face Detection App by Merolav Technologies. If you'd like to contribute, please follow our Contribution Guidelines.

**Issues**
If you encounter any issues or have suggestions, please open an issue on our GitHub Issues Page.

**License**
This project is licensed under the MIT License. See the LICENSE file for details.





