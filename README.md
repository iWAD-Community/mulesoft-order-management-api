# Order Management System - MuleSoft API

A complete **API-led connectivity** implementation demonstrating MuleSoft best practices.

## Architecture
```
┌─────────────────────────────────────────────────────┐
│                  EXPERIENCE LAYER                    │
│         /experience/orders/{orderId}                 │
│         Customer-friendly responses                  │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│                   PROCESS LAYER                      │
│              /api/orders/{orderId}                   │
│           Orchestrates all System APIs               │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│                   SYSTEM LAYER                       │
│  /api/products  /api/customers  /api/payments       │
│                 /api/shipments                       │
│            Direct data access                        │
└─────────────────────────────────────────────────────┘
```

## Endpoints

### System APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products |
| GET | `/api/products/{id}` | Get product by ID |
| POST | `/api/products` | Create new product |
| GET | `/api/customers` | Get all customers |
| GET | `/api/customers/{id}` | Get customer by ID |
| POST | `/api/customers` | Create new customer |
| GET | `/api/payments` | Get all payments |
| GET | `/api/payments/{id}` | Get payment by ID |
| GET | `/api/shipments` | Get all shipments |
| GET | `/api/shipments/{id}` | Get shipment by ID |

### Process API
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/orders/{orderId}` | Get combined order data |
| POST | `/api/orders` | Create new order |

### Experience API
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/experience/orders/{orderId}` | Customer-friendly order view |
| GET | `/experience/orders/{orderId}/status` | Quick order status |

## Technologies Used

- **MuleSoft Anypoint Platform** - Integration platform
- **Mule 4** - Runtime engine
- **DataWeave 2.0** - Data transformation
- **RAML** - API specification
- **REST** - API architecture

## Skills Demonstrated

- API-led Connectivity (3-tier architecture)
- DataWeave transformations
- HTTP Listener and Request components
- Error handling
- URI parameters and query parameters
- JSON data processing

## How to Run

1. Import project into Anypoint Studio
2. Right-click project → Run As → Mule Application
3. Test endpoints at `http://localhost:8081`

## Author

**Tinoonga W. Takarinda**
- MuleSoft Certified Developer (Level 1)
- LinkedIn: linkedin.com/in/tinoonga-takarinda
