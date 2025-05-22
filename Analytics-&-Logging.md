## **Section 1: Google Analytics**

### Summary of Implementation

We implemented Google Analytics 4 on both the frontend and backend of our application. On the frontend, we used the `react-ga4` library to track user behavior including login, page views, and interactions with sensitive images. On the backend, we used the Measurement Protocol to manually post events such as OCR completion, Gemini classification, and sensitive image tagging. All events include metadata like the type of content, action timestamp, and user engagement level.

<img width="1710" alt="Screenshot 2025-04-30 at 6 31 34 PM" src="https://github.com/user-attachments/assets/f2085f52-3f22-4fe1-b520-46a7c839b6f9" />

---

### **1.1 Metric 1: OCR Completions**

#### 1.1.a Visualization

<img width="283" alt="Screenshot 2025-04-30 at 6 41 05 PM" src="https://github.com/user-attachments/assets/66af6726-6be5-4f44-aeb2-e85b0646f249" /> 

*Event Count: 756*

#### 1.1.b Interpretation

This metric shows how many times the Google Vision API OCR call was successfully completed. A high number (756 events) indicates active engagement from users scanning their Google Photos. This validates the core functionality and demand of our application—users want to identify sensitive data in their media.

#### 1.1.c Limitations

- Does not distinguish OCR attempts from different users.
- Cannot capture failed OCRs unless manually logged.
- Repeated OCRs on the same image inflate totals.

---

### **1.2 Metric 2: Gemini Classifications**

#### 1.2.a Visualization

<img width="282" alt="Screenshot 2025-04-30 at 6 41 12 PM" src="https://github.com/user-attachments/assets/a5935213-5d4b-48d0-91ac-561c00ad85de" />

*Event Count: 397*

#### 1.2.b Interpretation

This tracks the number of successful Gemini API responses for sensitive content classification. The data shows consistent classification requests post-OCR, proving that most scanned images contained text worth evaluating. It also verifies integration between our AI components.

#### 1.2.c Limitations

- Classification type (SSN, Phone, etc.) not visible in summary view.
- No breakdown by image category or session.
- Failed API calls are not included unless explicitly caught and logged.

---

### **1.3 Metric 3: Image Marking**

#### 1.3.a Visualization

<img width="278" alt="Screenshot 2025-04-30 at 6 41 23 PM" src="https://github.com/user-attachments/assets/d2080be8-0102-4bc1-b425-2ebd51d10122" /> 

*Event Count: 4*

#### 1.3.b Interpretation

This metric tracks how many times users interacted with classification results and manually marked images as Sensitive or Not Sensitive. Though the count is low (4), it confirms the end-to-end functionality from scan to secure handling. User discretion plays a key role in final image labeling.

#### 1.3.c Limitations

- Small sample size doesn't provide enough trend insights.
- Misses user decisions if they exit without clicking either button.
- Data retention for these events is currently limited.

---

## **Section 2: Google Cloud Logging**

### Summary of Implementation

We configured Google Cloud Logging using the `@google-cloud/logging` package on the backend. Each backend event (Vision OCR, Gemini API call, Image Tagging) is logged with a custom entry containing metadata (timestamp, image URL, result type, etc.). On the frontend, we send logs via HTTP POST to a backend logging endpoint for critical interactions.

<img width="1710" alt="Screenshot 2025-04-30 at 6 32 58 PM" src="https://github.com/user-attachments/assets/322a2491-578a-4027-b4ec-aaff09b8863d" />

---

### **2.1 Frontend Implementation**

#### Log Output (GCP Logs Explorer)

<img width="732" alt="Screenshot 2025-04-30 at 6 42 43 PM" src="https://github.com/user-attachments/assets/8c8b7124-887f-4333-94df-b3b2c9aa617f" />

- Event: `"Downloaded Blurred Image"`
- Image ID: `"AMFXecmWRhnwc14055ddouxj8SrYfJdmHRiuBZwI7E5vmB0LcWgVCG7pQS21u1smf3weqoYxj_Z-w0GSЗtOj_LfiujAtwotrFg"`
- Timestamp: `"2025-05-01T01:30:57.577Z"`

These logs help track client behavior such as user decisions and API usage triggers.

---

### **2.2 Backend Implementation**

#### Log Output (GCP Logs Explorer)

<img width="408" alt="Screenshot 2025-04-30 at 6 43 20 PM" src="https://github.com/user-attachments/assets/83743d4f-2b8b-4282-88cb-359cc176caf5" />

- Event: `"Gemini Classification"`
- Result Type: `"Not Sensitive"`
- Timestamp: `"2025-05-01T01:27:48.784Z"`

These structured logs are queryable, exportable, and support visual correlation with API performance metrics.