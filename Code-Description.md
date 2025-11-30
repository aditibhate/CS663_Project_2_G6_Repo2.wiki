# Section 2 — Code Description

The TrashTalk Android project is a single–module Android app (app) that uses an ONNX model (trash.onnx) for waste detection and calls the Gemini API for recycling advice. Below is a description of the main files and how they fit together.

### 1 - Gradle & Configuration

* build.gradle.kts

This is the top-level Gradle build script for the project. It configures the Android and Kotlin    plugins that can be applied to modules but does not contain app logic itself.

* settings.gradle.kts

This file tells Gradle which modules belong to the project and includes the app module. It is required so Android Studio recognizes and builds the Android application correctly.

* gradle/libs.versions.toml

This TOML file centralizes the versions of the Android Gradle plugin, Kotlin, and library dependencies. The app’s build scripts read versions from here, including agp = "8.13.1", which may need to be adjusted if Android Studio does not support that plugin version.

### 2 - App Module Build & ProGuard

* app/build.gradle.kts

This is the module-level Gradle script for the Android app. It sets the namespace, SDK versions, and build types, and declares dependencies such as ONNX Runtime, coroutines, Material components, and ExifInterface. It is responsible for compiling the app and wiring in all the libraries needed for object detection and UI.

* app/proguard-rules.pro

This file is where code shrinking and obfuscation rules would go for release builds. In the current project it contains the default template and is not heavily customized, so most logic remains unobfuscated and easy to debug.

### 3 - Android Manifest & App Metadata

* app/src/main/AndroidManifest.xml

The manifest declares the app package (com.example.cvproject2), required permissions (CAMERA and INTERNET), and hardware features. It registers MainActivity as the launcher activity and GeminiResultsActivity as a secondary screen, and configures a FileProvider so the camera can safely write captured images for detection.

### 4 - Model & Assets

* app/src/main/assets/trash.onnx

This ONNX file is the trained YOLO-style model used for waste object detection. MainActivity loads this model at runtime with ONNX Runtime, and the model’s outputs drive the bounding boxes and class predictions shown in the UI.

### 5 - Kotlin Code (Main Application Logic)

* app/src/main/java/com/example/cvproject2/MainActivity.kt

MainActivity is the core of the app. It manages camera and gallery input, fixes image rotation, and runs the ONNX model through ONNX Runtime to detect waste objects. After detection, it draws bounding boxes on the image, displays class labels and confidence scores, and enables a “Gemini” button that, when pressed, converts the image to Base64 and calls the Gemini API for recycling advice. The file also includes post-processing (NMS, IoU), permission handling, and overall control flow; the app runs end-to-end once a valid Gemini API key is placed in GEMINI_API_KEY.

* app/src/main/java/com/example/cvproject2/GeminiResultsActivity.kt

GeminiResultsActivity is a simple results screen that receives the Gemini response text and a list of detected objects via Intent extras. It applies a dark-themed UI, shows a header with a back button, and displays the detected item summary and Gemini’s recycling suggestions in scrollable text views. Pressing the back button returns the user to MainActivity.

### 6 - Layouts & UI Resources

* app/src/main/res/layout/activity_main.xml

This layout defines the main screen for TrashTalk. It includes a title (“Trash Talk”), an ImageView that displays the selected or captured image with detections, a results TextView, and buttons for opening the camera, picking from the gallery, running detection, and launching Gemini. It’s the visual counterpart to all logic in MainActivity.

* app/src/main/res/layout/activity_gemini_results.xml

This layout defines the Gemini results screen used by GeminiResultsActivity. It has a header bar with a back ImageButton, a text area for listing detected items, and a scrollable area to show the Gemini-generated recycling tips, styled on a dark background to match the main activity.

* app/src/main/res/xml/file_paths.xml

This XML file declares the cache-path used by the FileProvider configured in the manifest. It allows the app to share image files between the camera and the app using content URIs instead of raw file paths, which is required on modern Android versions.

* app/src/main/res/xml/backup_rules.xml & data_extraction_rules.xml

These configuration files define rules for system backup and data extraction tooling. They follow Android’s default templates and do not change runtime behavior of the TrashTalk app itself.

* app/src/main/res/values/strings.xml

This file currently defines the application name (CVproject2). It could be expanded for more user-facing strings, but right now it only carries the base app name used by the system.

* app/src/main/res/values/colors.xml

This resource file defines named color values used in the app theme and UI (for example, background and accent colors). The dark blue/indigo tones in the layouts are coordinated with this file.

* app/src/main/res/values/themes.xml and app/src/main/res/values-night/themes.xml

These theme files define the light and night-mode themes that the app uses (based on Theme.AppCompat.Light.DarkActionBar). They control things like default background, text colors, and status bar appearance, which the activities build upon.

* app/src/main/res/drawable/ic_launcher_background.xml and ic_launcher_foreground.xml

These vector drawable files define the launcher icon layers for the app. They are used to generate adaptive icons in the different mipmap-*/ folders and do not affect the logic of detection or Gemini integration.

* app/src/main/res/mipmap-*/*

These folders contain the different density versions of the launcher icon (regular and round). They are standard Android launcher assets and simply control how the app icon looks on various screen densities.

### 7 - Testing Files

* app/src/test/java/com/example/cvproject2/ExampleUnitTest.kt

This is the default local unit test created by the Android Studio template. It contains a basic addition_isCorrect() test and is not specific to the TrashTalk functionality.

* app/src/androidTest/java/com/example/cvproject2/ExampleInstrumentedTest.kt

This instrumented test verifies the application context (checking the package name). It serves as a template for device-level tests but does not currently test the object detection or Gemini features.