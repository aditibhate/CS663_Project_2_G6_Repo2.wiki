# Section 3 - Testing 

### 1. Initial GUI

<p align="center">
<img width="500" height="1000" alt="Screenshot 2025-11-29 at 7 39 11 PM" src="https://github.com/user-attachments/assets/b249ee9c-2be5-4c04-9fbb-582e899eb8e3" />
</p>
<p align="center">
Fig 1.1
</p>

Description: This is the initial GUI before loading image or capturing image in the app . "Detect objects" button is used for detecting objects in the image with the help of a fine-tuned YOLO . "Get Recycling Tips" button is used for getting recycling tips with the help of GEMINI.

***

### 2. Detecting Objects

<p align="center">
<img width="500" height="1000" alt="1000038849" src="https://github.com/user-attachments/assets/030d92c7-aab5-49f2-b880-3186d6a0476d" />
</p>

<p align="center">
Fig 2.1
</p>

Description: This image shows how the objects are detected by capturing the trash and bounding boxes are drawn around them along with the confidence score. Below the image we can see the names of the objects detected along with the color of their bounding boxes(this helps in readability). 

<p align="center">
<img width="500" height="1000" alt="1000038850" src="https://github.com/user-attachments/assets/d187dd94-51f9-494f-9010-fb34471b12ab" />
</p>

<p align="center">
Fig 2.2
</p>

Description: This gives overall summary of how many items are present of each kind.

***

### Below shows some more images of app working on different trash images captured

<p align="center">
<img width="500" height="1000" alt="Screenshot_20251130-191928" src="https://github.com/user-attachments/assets/c155712c-86ed-41ca-8f9e-0ed4108ed032" />
</p>

<p align="center">
Fig 2.3
</p>

<p align="center">
<img width="500" height="1000" alt="Screenshot_20251130-192104 (1)" src="https://github.com/user-attachments/assets/821e86c2-0c4a-4cdf-8e47-9effd089a6c8" />
</p>

<p align="center">
Fig 2.4
</p>
<p align="center">
<img width="500" height="1000" alt="Screenshot_20251130-192158" src="https://github.com/user-attachments/assets/3886dc78-2dbc-4818-90e1-f0c09e97a216" />
</p>

<p align="center">
Fig 2.5
</p>

<p align="center">
<img width="500" height="1000" alt="Screenshot_20251130-192158" src="https://github.com/user-attachments/assets/ad8e8664-1cea-4519-ab89-05801a293d7f" />
</p>

<p align="center">
Fig 2.6
</p>

***


### 3. Recycling tips using GEMINI

<p align="center">
<img width="500" height="1000" alt="1000038855" src="https://github.com/user-attachments/assets/e4aec92c-c849-4bc1-86ea-152a10e11fdb" />
</p>

<p align="center">
Fig 3.1
</p>

Description: Image shows how image which were bounded by boxes are sent to GEMINI 2.0 pro along with the text ( detected objects ) . And we get results for the following questions:

                    1. Is it recyclable? (Yes/No)
                    2. How to recycle it properly
                    3. Which recycling bin it belongs to
                    4. Any special preparation needed (e.g., rinse, remove labels)

<p align="center">
<img width="500" height="1000" alt="1000038856" src="https://github.com/user-attachments/assets/1c02a1e8-75a6-45ce-84cb-0cb3eb09ffa3" />
</p>

<p align="center">
Fig 3.2
</p>

***

### 4. Final Working of the app

<p align="center">
<img width="500" height="1000" alt="Screenshot_20251130-192104 (2)" src="https://github.com/user-attachments/assets/49fee805-8fbd-49e5-b967-d3b26386da02" />
</p>

<p align="center">
Fig 4.1: Detection of objects
</p>

<p align="center">
<img width="500" height="1000" alt="Screenshot_20251130-192120" src="https://github.com/user-attachments/assets/a4de635a-6a7d-4922-8ce6-33b619dd19c3" />
</p>

<p align="center">
Fig 4.2: Recycling tips using GEMINI
</p>

<p align="center">
<img width="500" height="1000" alt="Screenshot_20251130-192123" src="https://github.com/user-attachments/assets/a0a38308-3adc-4faa-9cad-c257ae66d33b" />
</p>

<p align="center">
Fig 4.3: Recycling tips using GEMINI 
</p>

