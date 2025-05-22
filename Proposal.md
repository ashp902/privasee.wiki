## Overview
This web application connects to Google Photos and uses the Google Vision API to detect Personally Identifiable Information (PII) in images. Information that can uniquely identify individuals like Social Security Numbers, Driver's License Number, Employee ID, License Plate Number or sensitive data like Debit/Card Information, Screenshots of Passwords etc all come under PII. It automatically tags such content as sensitive and can optionally blur it to enhance privacy.

## User Flow
A user connects the Google Photos Account to the application and grants permission to access the photos. The Application then performs Optical Character Recognition (OCR) on the photos and Forwards the recognized text to Gemini AI, which determines if the text is sensitive data or not. If a text is tagged as sensitive, that image is then displayed on the dashboard along with the possible sensitive text. The user can then decide if the image should be blurred or they can tag it as not sensitive. If tagged as not sensitive the details of the image are stored in a database, so as to avoid repeated recognition by the application. If the user chooses to blur the image, that blurred image replaced the original image in their Google Photos Account.

## Features
* Google Photos Integration – Securely access and analyze images from your Google Photos library.
* PII Detection – Uses Google Vision API to recognize sensitive data such as text (OCR), and documents.
* Auto-Tagging – Marks detected PII-containing images as sensitive.
* Blurring & Redaction – Option to automatically blur detected sensitive content.
* User Control – View, confirm, or override detected PII before applying blurring.
* Privacy-Focused – No images are stored on servers; everything is processed in real-time.
* Smart Memory - Deatisl of images tagged as not sensitive by users will be stored in database to avoid redundancy.

## System Diagram
<img width="928" alt="image" src="https://github.com/user-attachments/assets/77d1900f-32ef-4b26-a5e4-71b83bcf1984" />

## Architecture
![image](https://github.com/user-attachments/assets/205ea1ae-bb01-493e-a075-739c25324da0)

## Interface Mockup
Landing Page (Login screen)
<img width="959" alt="image" src="https://github.com/user-attachments/assets/a74062e5-a08c-423d-a629-ce684ea51ebc" />

Homepage (after login)
<img width="1191" alt="image" src="https://github.com/user-attachments/assets/0dd695de-0757-44c6-a7cb-8b6b71a27db4" />

Look at what is sensitive in each image and take appropriate actions
<img width="848" alt="image" src="https://github.com/user-attachments/assets/ab1e413b-ab5c-46a2-b14f-990d810107b4" />



