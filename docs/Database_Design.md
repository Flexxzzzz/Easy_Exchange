# Database Design – Easy Exchange

## 1. Database Overview
The Easy Exchange database stores currencies, exchange shops,
exchange rates and administrator information.

## 2. Database Tables

### Table 1: Currencies

| Attribute | Data Type | Constraint |
|---|---|---|
| currency_id | INTEGER | Primary Key |
| currency_code | VARCHAR(3) | UNIQUE, NOT NULL |
| currency_name | VARCHAR(100) | NOT NULL |
| currency_symbol | VARCHAR(10) | |

### Table 2: Exchange_Shops

| Attribute | Data Type | Constraint |
|---|---|---|
| shop_id | INTEGER | Primary Key |
| shop_name | VARCHAR(100) | NOT NULL |
| address | VARCHAR(255) | NOT NULL |
| phone | VARCHAR(20) | |
| opening_hours | VARCHAR(100) | |
| latitude | DECIMAL(9,6) | |
| longitude | DECIMAL(9,6) | |

### Table 3: Exchange_Rates

| Attribute | Data Type | Constraint |
|---|---|---|
| rate_id | INTEGER | Primary Key |
| shop_id | INTEGER | Foreign Key, NOT NULL |
| currency_id | INTEGER | Foreign Key, NOT NULL |
| buying_rate | DECIMAL(12,6) | NOT NULL, > 0 |
| selling_rate | DECIMAL(12,6) | NOT NULL, > 0 |
| updated_at | DATETIME | NOT NULL |

All rates represent THB per unit of foreign currency.
Each shop has one current rate record per currency.
UNIQUE (shop_id, currency_id)

### Table 4: Administrators

| Attribute | Data Type | Constraint |
|---|---|---|
| admin_id | INTEGER | Primary Key |
| username | VARCHAR(50) | UNIQUE, NOT NULL |
| email | VARCHAR(100) | UNIQUE, NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |

## 3. Database Relationships

- One exchange shop can have many exchange rates.
- One currency can appear in many exchange rate records.
- Administrators manage shop information and exchange rates.

## 4. Entity Relationship Diagram

```mermaid
erDiagram
    EXCHANGE_SHOPS ||--o{ EXCHANGE_RATES : provides
    CURRENCIES ||--o{ EXCHANGE_RATES : has

    EXCHANGE_SHOPS {
        int shop_id PK
        string shop_name
        string address
        string phone
        string opening_hours
        decimal latitude
        decimal longitude
    }

    CURRENCIES {
        int currency_id PK
        string currency_code UK
        string currency_name
        string currency_symbol
    }

    EXCHANGE_RATES {
        int rate_id PK
        int shop_id FK
        int currency_id FK
        decimal buying_rate
        decimal selling_rate
        datetime updated_at
    }

    ADMINISTRATORS {
        int admin_id PK
        string username UK
        string email UK
        string password_hash
    }
```

## 5. Data Integrity
- Primary keys uniquely identify records.
- Foreign keys maintain valid relationships.
- Currency codes must be unique.
- Exchange rates must be positive.
- Administrator passwords must be securely hashed.

## 6. Offline Access
Previously viewed shop addresses can be stored in the
browser cache for offline access.

## 7. Security
Only authenticated and authorized administrators can
modify exchange shop information and currency rates.

## 8. Conclusion
This database design supports currency search, exchange
rate comparison, shop locations and administrator management.
