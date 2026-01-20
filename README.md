
# Checkout API-first Service

---

## About
A lightweight **checkout service** built with **Java (Spring Boot)**, following clean architecture principles and documented with an **OpenAPI Specification**.  
It demonstrates a modular approach to cart, checkout, payment, and order management with in-memory persistence for easy demo and testing.

---

## Features
- **Cart Management** – create carts, add items, view contents
- **Checkout Flow** – compute totals with coupons, tax, shipping
- **Order Lifecycle** – track order states (`AwaitingPayment`, `Paid`, `Failed`)
- **Payment Providers** – configurable providers (`CreditCardPay`, `PaypalPay`, `CashOnDelivery`)
- **API-First** – documented with an **OpenAPI Specification (openapi.yaml)**
- **In-Memory Persistence** – quick demo setup, easily swappable for a database

---

## Project structure
```
checkout-service/
├─ src/main/
│  ├─ java/com/checkoutservice/
│  │  ├─ api/             # API Layer (Controllers / REST endpoints)
│  │  ├─ app/             # Application Layer (Orchestration)
│  │  │  └─ beans/        # request/response models
│  │  ├─ domain/          # Core business logic
│  │  │  ├─ cart/
│  │  │  ├─ order/
│  │  │  ├─ pricing/
│  │  │  └─ payment/
│  │  └─ persistence/     # Persistance Layer (Infra / Repository contracts)
│  │
│  ├─ resources/
│  │  ├─ openapi.yaml         # API contract
│  │  └─ application.properties
│  │
│  ├─ docs/                # UML diagrams
│  │
├─ pom.xml
└─ README.md
```

---

## API Specification

This project includes a full **OpenAPI specification** describing all REST endpoints, request/response models, and error structures.

**OpenAPI file:** ["src/main/resources/checkout-service-api.yaml"](src/main/resources/checkout-service-api.yaml)

You can view the specification using Swagger UI (online): https://editor.swagger.io

---

## Build and package
```
mvn clean package
```

---

## Launching the service
We need to launch the jar generated above.
```
java -jar target/checkout-service.jar
```
⚠️ Service is live at http://localhost:8080

---

## API Quickstart (using cURL)
⚠️ Note: Recommended to use Git Bash

Example requests using cURL:
```
# 1. Create a cart
curl -X POST http://localhost:8080/carts \
  -H "Content-Type: application/json" \
  -d '{"currency":"USD"}'

# sample responce: { "cartId": "c_123" }
 
# 2. Add item
curl -X POST http://localhost:8080/carts/c_123/items \
  -H "Content-Type: application/json" \
  -d '{"productId":"prod-101","qty":2,"unitPrice":10.0}'

# 3. View Cart
curl http://localhost:8080/carts/c_123

# 4. Start checkout
curl -X POST http://localhost:8080/checkouts \
  -H "Content-Type: application/json" \
  -d '{
    "cartId": "c_123",
    "currency": "USD",
    "couponCode": "WELCOME10",
    "coupons": ["WELCOME10", "VIP15"],
    "taxRate": 0.15,
    "shippingCost": 5.0,
    "shippingThreshold": 50.0,
    "paymentProvider": "CreditCardPay"
  }'

# 5. Get order
curl http://localhost:8080/orders/o_456
```

---

## UML Diagrams
All high quality diagrams can be found under [Docs Directory](docs)

### 1) Class Diagram
![Class Diagram](docs/class_diagram.png)

### 2) Component / Layer Diagram
![Component Diagram](docs/component_layer_diagram.png)

### 3) Sequence Diagram (Start Checkout)
![Start Checkout Sequence Diagram](docs/sequence_diagram_startCheckout.png)

### 4) Sequence Diagram (Create Cart)
![Create Cart Sequence Diagram](docs/sequence_diagram_createCart.png)

### 5) Sequence Diagram (Add Item)
![Add Item Sequence Diagram](docs/sequence_diagram_addItem.png)

### 6) Sequence Diagram (Get Order)
![Get Order Sequence Diagram](docs/sequence_diagram_getOrder.png)

### 7) Sequence Diagram (Get Cart)
![Get Cart Sequence Diagram](docs/sequence_diagram_getCart.png)
