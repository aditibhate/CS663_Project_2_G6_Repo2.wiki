# Section 1 – Execution Instructions

This section explains how to download, open, and run the TrashTalk Android App after clicking the GitHub link submitted in Canvas.

### Step 1 - Open the GitHub Repository
After clicking the GitHub link provided in Canvas, you will arrive on the repository homepage.


**Screenshot 1.1 — GitHub Repository Homepage**


<img width="1448" height="713" alt="Screenshot 2025-11-30 at 2 19 52 PM" src="https://github.com/user-attachments/assets/6e4b1ddd-1dab-4f30-a861-0fd76db2e895" />

---

* **OPTION A — Download the Project as ZIP**
    * Download the ZIP File
    * Extract the ZIP File
    * Locate the downloaded ZIP file in your computer
    * Right-click → Extract All
    * Open the extracted folder
The unzipped folder should contain the standard Android project structure
(e.g., app/, gradle/, build.gradle, etc.).


**Screenshot 1.2 — Download ZIP**

<img width="1199" height="720" alt="Screenshot 2025-11-30 at 2 20 09 PM" src="https://github.com/user-attachments/assets/57f46fdb-8432-480b-afdb-0b46d11629f8" />


**Screenshot 1.3 — Unzipped Project Directory**

<img width="917" height="435" alt="Screenshot 2025-11-30 at 2 22 11 PM" src="https://github.com/user-attachments/assets/53686fbc-d44d-4c59-b4aa-2fb6641a84be" />


---
* **OPTION B — Clone the Project Using GitHub Link**
    * On GitHub, Copy the HTTPS URL
    * Open Android Studio
    * On Welcome Screen → click Get from VCS
    * Paste the GitHub Clone URL
    * Choose a local folder
    * Click Clone

Android Studio will fetch and open the project automatically


**Screenshot 1.4 — Copy Clone URL**

<img width="1452" height="713" alt="Screenshot 2025-11-30 at 2 23 01 PM" src="https://github.com/user-attachments/assets/6fa351ac-f135-4197-8530-a0b9c6330d08" />


**Screenshot 1.5 — Android Studio “Clone Repository” Window**

<img width="806" height="647" alt="Screenshot 2025-11-30 at 2 24 50 PM" src="https://github.com/user-attachments/assets/e6203ff9-fe11-4a6e-9b34-af56a9fe8782" />


---
### Step 2 - Open the Project in Android Studio
After downloading or cloning, Android Studio will prompt to open the project.
1. Select the extracted or cloned TrashTalk project folder
2. Allow Gradle to sync
3.Ensure Android Studio is fully up to date
(Android Studio → Check for Updates)
4. Confirm no errors appear

**Screenshot 1.6 — Project Loaded in Android Studio**

<img width="1396" height="872" alt="Screenshot 2025-11-30 at 2 25 30 PM" src="https://github.com/user-attachments/assets/8ad43f6a-a857-40f5-88b0-6639fc7eec5b" />

---
### Step 3 - Run the Application
Select a Device
1. Connect a physical Android device (USB debugging ON)
OR launch an Android Emulator
2. Select the device from the device dropdown in Android Studio

Screenshot 1.7 — Device/Emulator Selected

<img width="1390" height="842" alt="Screenshot 2025-11-30 at 3 38 27 PM" src="https://github.com/user-attachments/assets/fba4011b-527f-433c-a511-021d099c97c0" />



Build & Run the App
1. Before running Gemini features, ensure that a valid Gemini API key is placed in the GEMINI_API_KEY variable inside MainActivity.kt

Located at - app/src/main/java/com/example/cvproject2/MainActivity.kt

2. The app runs end-to-end once a valid Gemini API key is placed in GEMINI_API_KEY.

3. Click the Run ▶ button in Android Studio

4. The app will install and automatically launch on the device



Screenshot 1.8 — Update your GEMINI_API_KEY ( Gemini 2.0 pro should be enabled ) in MainActivity.kt

<img width="1396" height="872" alt="Screenshot 2025-11-30 at 3 29 30 PM" src="https://github.com/user-attachments/assets/c22d3d8a-ee52-4602-a487-e7318ced6430" />



Screenshot 1.9 — TrashTalk App Launch Screen

<img width="1396" height="872" alt="Screenshot 2025-11-30 at 10 21 36 PM" src="https://github.com/user-attachments/assets/2a165eb1-7937-4545-bb21-fc0726a66ede" />
Description of above image: Initial Gui 

<img width="1396" height="872" alt="Screenshot 2025-11-30 at 10 22 10 PM" src="https://github.com/user-attachments/assets/4beab889-de15-46a7-a1e0-96d2ceffbd17" />
Description of above image: GUI when objects are detected

<img width="1396" height="872" alt="Screenshot 2025-11-30 at 10 22 41 PM" src="https://github.com/user-attachments/assets/f149e7ca-1475-4e51-b1ac-8221ba969fe8" />
Description of above image: GUI when recycling tips are given
