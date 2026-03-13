# CTSE Lab 06 – Event Driven Microservices with Apache Kafka (KRaft Mode)

## Module
SE4010 – Current Trends in Software Engineering

## Lab
Lab 06 – Event Driven Architecture using Apache Kafka

## Objective
This lab demonstrates how to build an **event-driven microservices architecture** using **Spring Boot**, **Apache Kafka**, and **Docker**.  

The system consists of multiple microservices that communicate asynchronously using **Kafka events** instead of direct REST communication.

The lab also demonstrates:
- Microservice architecture
- API Gateway routing
- Event-driven communication
- Kafka message publishing and consuming
- Containerized deployment using Docker Compose

---

# Microservices Overview

| Service | Port | Responsibility |
|------|------|------|
| API Gateway | 8080 | Routes client requests |
| Order Service | 8081 | Creates order and publishes Kafka event |
| Inventory Service | 8082 | Consumes order event and updates stock |
| Billing Service | 8083 | Consumes order event and generates invoice |
| Kafka Broker | 9092 | Event streaming platform |

---

# Event Driven Flow

1. Client sends a request to create an order.

```
POST /orders
```

2. API Gateway forwards the request to **Order Service**.

3. Order Service publishes an event to Kafka topic:

```
order-topic
```

4. Kafka broker distributes the event.

5. Inventory Service consumes the event and updates stock.

6. Billing Service consumes the event and generates an invoice.

---

# Technology Stack

| Technology | Purpose |
|------|------|
| Spring Boot | Microservices development |
| Spring Cloud Gateway | API Gateway |
| Apache Kafka | Event messaging |
| Docker | Containerization |
| Docker Compose | Multi-container orchestration |
| Maven | Build tool |
| Postman | API testing |

---

# Project Structure

```
microservices-kafka-lab
│
├── api-gateway
│
├── order-service
│
├── inventory-service
│
├── billing-service
│
└── docker-compose.yml
```

---

# API Endpoint

### Create Order

```
POST /orders
```

Example Request:

```json
{
  "orderId": "ORD-1001",
  "item": "Laptop",
  "quantity": 1
}
