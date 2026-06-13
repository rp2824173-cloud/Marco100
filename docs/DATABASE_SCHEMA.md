# Marco100 Database Schema

## Core Tables

### 1. Users (Customers & Admin)
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone VARCHAR(20),
    address TEXT,
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(100),
    user_type ENUM('customer', 'admin', 'technician'),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2. Products
```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(100),
    base_price DECIMAL(10, 2),
    specifications JSONB,
    warranty_months INT DEFAULT 12,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3. Subscription Plans
```sql
CREATE TABLE subscription_plans (
    id SERIAL PRIMARY KEY,
    product_id INT REFERENCES products(id),
    plan_name VARCHAR(100),
    description TEXT,
    price_per_month DECIMAL(10, 2),
    service_coverage TEXT,
    max_repairs_per_year INT,
    response_time_hours INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4. Orders
```sql
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES users(id),
    product_id INT REFERENCES products(id),
    subscription_plan_id INT REFERENCES subscription_plans(id),
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    delivery_date TIMESTAMP,
    status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled'),
    total_price DECIMAL(10, 2),
    payment_status ENUM('pending', 'completed', 'failed'),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5. Service Requests
```sql
CREATE TABLE service_requests (
    id SERIAL PRIMARY KEY,
    order_id INT REFERENCES orders(id),
    customer_id INT REFERENCES users(id),
    product_id INT REFERENCES products(id),
    request_type ENUM('maintenance', 'repair', 'inspection'),
    description TEXT,
    priority ENUM('low', 'medium', 'high', 'urgent'),
    status ENUM('open', 'assigned', 'in_progress', 'completed', 'cancelled'),
    assigned_technician_id INT REFERENCES users(id),
    request_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completion_date TIMESTAMP,
    cost DECIMAL(10, 2),
    parts_used JSONB,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 6. Service History
```sql
CREATE TABLE service_history (
    id SERIAL PRIMARY KEY,
    product_id INT REFERENCES products(id),
    customer_id INT REFERENCES users(id),
    service_request_id INT REFERENCES service_requests(id),
    service_type VARCHAR(100),
    issue_description TEXT,
    solution_applied TEXT,
    parts_replaced TEXT,
    labor_hours DECIMAL(5, 2),
    service_cost DECIMAL(10, 2),
    technician_id INT REFERENCES users(id),
    service_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 7. Product Performance Metrics
```sql
CREATE TABLE product_metrics (
    id SERIAL PRIMARY KEY,
    product_id INT REFERENCES products(id),
    total_units_sold INT DEFAULT 0,
    average_repair_frequency DECIMAL(5, 2),
    common_issues JSONB,
    reliability_score DECIMAL(3, 2),
    customer_satisfaction DECIMAL(3, 2),
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 8. Customer Recommendations
```sql
CREATE TABLE recommendations (
    id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES users(id),
    recommended_product_id INT REFERENCES products(id),
    recommendation_type ENUM('based_on_history', 'upgrade', 'complementary', 'maintenance'),
    reason TEXT,
    confidence_score DECIMAL(3, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP
);
```

## Relationships

```
Users (1) ──── (Many) Orders
Products (1) ──── (Many) Orders
Products (1) ──── (Many) Subscription_Plans
Orders (1) ──── (Many) Service_Requests
Users (1) ──── (Many) Service_Requests (as customer)
Users (1) ──── (Many) Service_Requests (as technician)
Service_Requests (1) ──── (Many) Service_History
Products (1) ──── (1) Product_Metrics
Customers (1) ──── (Many) Recommendations
```
