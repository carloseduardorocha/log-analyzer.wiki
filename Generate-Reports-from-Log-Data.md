## 🚀 Generate Reports from Log Data

### Overview

After processing the log files and storing the relevant information in the database, you can generate CSV reports with detailed data. The reports include:

* Requests by consumer
* Requests by service
* Average times for `request`, `proxy`, and `gateway` by service

The reports are generated through specific API endpoints and are available for download once processed.

---

## **First of All**

### 📄 Postman Documentation

To streamline API testing, you can use the Postman collection specifically created for this project. It contains all the necessary endpoints, making it easier to test and validate functionality. [Click Here](https://documenter.getpostman.com/view/15465603/2sAYJ1mNeY) to access the Postman documentation.

---

## **Pre-requisite**

## 📝 Step 1: Process Log Files

Before generating reports, you must first process the log files as described in the **Processing Log Files** section. This will ensure that the database has the necessary data to generate the reports.

---

## 📊 Step 2: Generate Reports
You can generate the following reports using the endpoints provided:

**1. Requests by Consumer:**
Generate a CSV report detailing the number of requests made by each consumer.

**Endpoint:**
```bash
GET:http://log-analyzer.local:91/v1/reports/requests-by-consumer
```

**Example Response:**
```json
{
    "data": {
        "url": "http://log-analyzer.local:91/storage/reports/1734578487_requests_by_consumer.csv"
    },
    "success": true,
    "message": "Request by customer report successfully generated!"
}
```

* The CSV file will be saved in the following directory:
```bash
storage/app/public/reports
```

***

**2. Requests by Service:**
Generate a CSV report detailing the number of requests made to each service.

**Endpoint:**
```bash
GET:http://log-analyzer.local:91/v1/reports/requests-by-service
```

**Example Response:**
```json
{
    "data": {
        "url": "http://log-analyzer.local:91/storage/reports/1734578499_requests_by_service.csv"
    },
    "success": true,
    "message": "Request by service report successfully generated!"
}
```

* The CSV file will be saved in the following directory:
```bash
storage/app/public/reports
```

***

**3. Average Times by Service:**
Generate a CSV report with the average times for `request`, `proxy`, and `gateway` for each service.

**Endpoint:**
```bash
GET:http://log-analyzer.local:91/v1/reports/average-times-by-service
```

**Example Response:**
```json
{
    "data": {
        "url": "http://log-analyzer.local:91/storage/reports/1734578507_average_times_by_service.csv"
    },
    "success": true,
    "message": "Average times by service report successfully generated!"
}
```

* The CSV file will be saved in the following directory:
```bash
storage/app/public/reports
```

***

## ⚡ Key Notes

* The reports are available for download using the URLs provided in the API responses.
* All reports are stored in the following directory:
```bash
storage/app/public/reports
```
* Ensure log files have been processed before generating reports, as the reports depend on the data stored in the database.


***

## Got any questions? Watch the tutorial video!

* If you have any doubts about generating CSV reports from your data, check out our tutorial video for a step-by-step guide. [Watch the tutorial here](https://www.loom.com/share/70a3fb907e814acc849b299400ba37d5).