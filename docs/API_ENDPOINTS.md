# Marco100 API Endpoints

## Authentication Endpoints

### POST /api/auth/register
Register a new customer
- Body: `{ email, password, firstName, lastName, phone }`
- Returns: JWT token, user data

### POST /api/auth/login
Login user
- Body: `{ email, password }`
- Returns: JWT token, user data

### POST /api/auth/logout
Logout user

## Customer Endpoints

### GET /api/customers/:id
Get customer profile

### PUT /api/customers/:id
Update customer profile

### GET /api/customers/:id/orders
Get customer's orders

### GET /api/customers/:id/service-requests
Get customer's service requests

### GET /api/customers/:id/recommendations
Get personalized recommendations for customer

## Product Endpoints

### GET /api/products
List all products with pagination

### GET /api/products/:id
Get product details

### GET /api/products/:id/specs
Get product specifications

### GET /api/products/:id/metrics
Get product performance metrics

## Order Endpoints

### POST /api/orders
Create new order
- Body: `{ customerId, productId, subscriptionPlanId, deliveryAddress }`
- Returns: Order confirmation

### GET /api/orders/:id
Get order details

### PUT /api/orders/:id
Update order status

### GET /api/orders
List all orders (admin)

## Subscription Endpoints

### GET /api/subscriptions
List all subscription plans

### GET /api/subscriptions/:id
Get subscription plan details

### POST /api/subscriptions/:customerId/upgrade
Upgrade customer subscription

## Service Request Endpoints

### POST /api/service-requests
Create service request
- Body: `{ orderId, customerId, description, priority }`
- Returns: Service request ticket

### GET /api/service-requests/:id
Get service request details

### PUT /api/service-requests/:id
Update service request status

### GET /api/service-requests/:id/history
Get full service history

### PATCH /api/service-requests/:id/assign
Assign technician to service request

### POST /api/service-requests/:id/complete
Complete service request with cost and notes

## Analytics & Recommendations Endpoints

### GET /api/analytics/products/:id/reliability
Get product reliability score based on service data

### GET /api/analytics/products/:id/common-issues
Get common issues for a product

### GET /api/analytics/customers/:id/service-patterns
Get customer service patterns

### GET /api/recommendations/generate/:customerId
Generate recommendations for customer based on:
- Service history
- Product issues
- Similar customer behavior
- Maintenance needs

## Admin Endpoints

### GET /api/admin/dashboard
Admin dashboard data

### GET /api/admin/service-tickets
List all service tickets

### GET /api/admin/technicians
Manage technicians

### GET /api/admin/reports
Generate reports
