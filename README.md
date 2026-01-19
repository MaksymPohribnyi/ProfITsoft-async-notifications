# 🎯 About The Project
## 📧 Notification Service
A sample microservice built with Java & Spring Boot designed to handle asynchronous email notifications. This service consumes messages from Kafka, processes email delivery via SMTP, and ensures reliability through a sophisticated retry mechanism backed by Elasticsearch logging.

### 🔗 Related Services
This project consists of two microservices:
- `rest-insurance` — Insurance Policy Service (REST Producer)
- `notification-service` — Email Notification Consumer (This Service)

> **Note:** The Insurance Policy Service implementation resides in a separate repository and **cloned into this repository as a folder** for convenient local development and deploy.
>
> 👉 **[Insurance Policy Service (Original repository)](https://github.com/MaksymPohribnyi/ProfITsoft-spring-rest)**

---

## 🛠️ Built With

* **Java 21** 
* **Spring Kafka** 
* **Spring Data Elasticsearch & Kibana**
* **Testcontainers**
* **Awaitility** 


---

## 🚀 Getting Started

To get a local copy up and running, follow these simple steps.

### 1.  Clone the repository
```bash
git clone https://github.com/MaksymPohribnyi/ProfITsoft-async-notifications.git
cd profITsoft-async-notifications
```

### 2. Environment configuration
Create a .env file in the root directory. You can use .env.origin as a reference

> 🔑 How to Get SMTP Password (Google)
> 
> To use Gmail as an SMTP server, you must use an "App Password" instead of your regular email password.
>
> Step 1: [Enable 2-Step Verification (2FA)](https://support.google.com/accounts/answer/185839) 
>
> Step 2: [Generate an App Password](https://support.google.com/mail/answer/185833)

### 3. Running the application using Docker Compose
The system requires Kafka, Zookeeper, and Elasticsearch to be running.

```bash
# Build and start the entire services
docker-compose up -d --build
```

## 🔄 Async Workflow

### Producer — Insurance Policy Service

The process starts in the **Insurance Policy Service** `rest-insurance`.

- **Endpoint:** `POST /api/clients`
- **Action:** When a client is successfully created, the service publishes an event to **Kafka**.
- The REST API responds immediately, while the email notification workflow continues **asynchronously in the background**.

---

### Kafka Consumer — Notification Service

The **Notification Service** listens for events and processes email delivery.

- **Kafka Topic:** `email-sending-tasks`
- **Consumer Group:** `notification-service`
- **Flow:** Consumes messages from Kafka -> Sends emails via **SMTP** -> Applies retry logic on failures -> Logs delivery attempts and errors to **Elasticsearch**
