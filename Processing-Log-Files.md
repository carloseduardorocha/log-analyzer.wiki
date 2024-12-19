## 🚀 Processing Log Files

### Overview

The Log Analyzer application allows you to process log files by extracting relevant information and saving it into the database. The application ensures that files are processed one by one and automatically deletes processed files to optimize storage usage.

---

## **First of All**

### 📄 Postman Documentation

To streamline API testing, you can use the Postman collection specifically created for this project. It contains all the necessary endpoints, making it easier to test and validate functionality. [Click Here](https://documenter.getpostman.com/view/15465603/2sAYJ1mNeY) to access the Postman documentation.

---
### 📁 Step 1: Add Log Files
1. Place your log files in the following directory of the project:
```bash
storage/app/public/logs-to-process
```

* You can add multiple log files at once.
* The application processes each file sequentially and removes the original file after processing.
* For local testing, sample log files are available in the following directory:
```bash
storage/app/public/test-files
```

---

### 📬 Step 2: Trigger File Processing
1. Use a tool like Postman to send the request to process the files.

**Endpoint:**
```bash
POST:http://log-analyzer.local:91/v1/logs/process
```

* This route triggers the processing of all log files in the `logs-to-process` folder.

---

### 📊 Step 3: Monitor the Processing Jobs
1. After initiating the request, you can monitor the progress of the jobs through **Laravel Horizon**.

**Horizon Dashboard:**
```bash
http://log-analyzer.local:91/horizon
```

* The dashboard provides detailed information about the jobs:
* Pending Jobs: Jobs that are queued for processing.
* Successful Jobs: Jobs that were successfully executed.
* Failed Jobs: Jobs that encountered errors during processing.

2. Once there are no more pending jobs, all files have been processed successfully.

---

### ⚡ Key Notes

* Processed log files are automatically deleted to free up storage space.
* Ensure Horizon is running and accessible to track job statuses effectively.
* A Postman collection and documentation for the API routes will be made available soon for easier interaction with the endpoints.

***

## Got any questions? Watch the tutorial video!

* If you have any doubts about processing log files and extracting important information, check out our tutorial video for a step-by-step guide. [Watch the tutorial here](https://www.loom.com/share/c8a855278ba54fe98aff3d2665430905?sid=52be6883-ba31-4318-a191-321b5a13f13c).