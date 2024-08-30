# Dream Team Project

The Dream Team project makes it possible to connect developers and business projects.

## Main features

- Fill out a quote request form to send the client request
- Form is available on French and English

## Actors (roles)

- Unregistered user: a manager/HR who has not yet created an account who asks for information/quotes on the possibility of bringing a fleet of developers into Dream Team 


## Various

- Persona: manager/HR


- Project management

- From the moment features are detailed: models, graphic charter, typo

## Database design and modeling

### Data Dictionary

#### Entity : consumer

| Attribute | Type | Length/precision | Compulsory | Example |
| --- | --- | --- | --- | --- | 
| request_number| INT| SERIAL | Yes | 1, 2, 3 |
| firstname | varchar | 100 | Yes | Alice |
| lastname | varchar| 100 | Yes | Brown |
| email | varchar | 255 | Yes | alice.brown@jolimail.io |
| role | varchar | 50 | Yes | chapter manager |
| message | varchar | 2000 | Yes | Hello, I would like more information about the Dream Team concept. I potentially have developer teams to integrate into your tool. Best regards,  Alice Brown (Chapter Manager)

 |

#### Entity : Team Sizes

| Attribute | Type | Length/precision | Compulsory | Example |
| --- | --- | --- | --- | --- | 
| team_size_id | INT | SERIAL | Yes | 1, 2, 3|
| team_size_range | varchar | 50 | Yes | "Less than 200", "From 200 to 1000", "More than 1000"|

#### Entity : Company Sizes

| Attribut | Type | Length/precision | Example | Example |
| --- | --- | --- | --- | --- | 
| company_size_id | INT | SERIAL | Yes | 1, 2, 3|
| company_size_range| varchar | 50 | Yes | "Less than 1000", "From 1000 to 10000", "More than 10000" |

### Conceptual Data Model
![mcd](https://github.com/user-attachments/assets/59b0960a-51cc-4604-9893-60904445e0b1)


### Relational Data Logical Model
![mld](https://github.com/user-attachments/assets/d12b8b3f-e98a-4f1d-9a3f-a1349290b4f2)

### Physical Data Model
```sql
DROP TABLE IF EXISTS t_customers, t_company_sizes, t_team_sizes;


CREATE TABLE t_company_sizes (
    company_size_id SERIAL,
    company_size_range VARCHAR(50) NOT NULL,
    CONSTRAINT t_company_sizes_pkey PRIMARY KEY (company_size_id)
);

CREATE TABLE t_team_sizes (
    team_size_id SERIAL,
    team_size_range VARCHAR(50) NOT NULL,
    CONSTRAINT t_team_sizes_pkey PRIMARY KEY (team_size_id)
);

CREATE TABLE t_customers (
    request_number INT GENERATED ALWAYS AS IDENTITY,
    customer_firstname VARCHAR(200) NOT NULL,
    customer_lastname VARCHAR(200) NOT NULL,
    customer_email VARCHAR(255) NOT NULL,
    customer_phone_number VARCHAR(25) NOT NULL,
    customer_role VARCHAR(50), 
    customer_company_name VARCHAR(200) NOT NULL,
    customer_message VARCHAR(2000) NOT NULL,
    team_size_id INT NOT NULL,
    company_size_id INT NOT NULL,
    CONSTRAINT t_customers_pkey PRIMARY KEY (request_number),
    CONSTRAINT t_customers_t_team_sizes_fkey FOREIGN KEY (team_size_id) 
		REFERENCES t_team_sizes(team_size_id),
	CONSTRAINT t_customers_t_company_sizes_fkey FOREIGN KEY (company_size_id) 
		REFERENCES t_company_sizes(company_size_id)
);

```

## Implementation of the database

### Script DDL de mise en place de la base de données
```sql
DROP TABLE IF EXISTS t_customers, t_company_sizes, t_team_sizes;

CREATE TABLE t_customers (
    request_number INT GENERATED ALWAYS AS IDENTITY,
    customer_firstname VARCHAR(200) NOT NULL,
    customer_lastname VARCHAR(200) NOT NULL,
    customer_email VARCHAR(255) NOT NULL,
    customer_phone_number VARCHAR(25) NOT NULL,
    customer_company_name VARCHAR(200) NOT NULL,
    customer_role VARCHAR(50), 
    customer_message VARCHAR(2000) NOT NULL,
    team_size_id INT NOT NULL,
    company_size_id INT NOT NULL,
    CONSTRAINT t_customers_pkey PRIMARY KEY (request_number),
    CONSTRAINT t_customers_t_team_sizes_fkey FOREIGN KEY (team_size_id) REFERENCES t_team_sizes(team_size_id),
    CONSTRAINT t_customers_t_company_sizes_fkey FOREIGN KEY (company_size_id) REFERENCES t_company_sizes(company_size_id)
);

CREATE TABLE t_company_sizes (
    company_size_id SERIAL,
    company_size_range VARCHAR(50) NOT NULL,
    CONSTRAINT t_company_sizes_pkey PRIMARY KEY (company_size_id)
);

CREATE TABLE t_team_sizes (
    team_size_id SERIAL,
    team_size_range VARCHAR(50) NOT NULL,
    CONSTRAINT t_team_sizes_pkey PRIMARY KEY (team_size_id)
);
```

### Data Initialization DML Script
```sql
DELETE FROM t_customers;

-- Insertion des tailles de compagnies
INSERT INTO t_company_sizes (company_size_range) VALUES ('Less than 1000');
INSERT INTO t_company_sizes (company_size_range) VALUES ('From 1000 to 10000');
INSERT INTO t_company_sizes (company_size_range) VALUES ('More than 10000');

-- Insertion des tailles d'équipes
INSERT INTO t_team_sizes (team_size_range) VALUES ('Less than 200');
INSERT INTO t_team_sizes (team_size_range) VALUES ('From 200 to 1000');
INSERT INTO t_team_sizes (team_size_range) VALUES ('More than 1000');

-- Insertion de quatre enregistrements dans la table t_customers
INSERT INTO t_customers (
    customer_firstname, customer_lastname, customer_email, 
    customer_phone_number, customer_company_name, customer_role, 
    customer_message, team_size_id, company_size_id
) VALUES
('John', 'Doe', 'john.doe@example.com', '555-1234', 'Acme Corp', 'Manager', 
 'Looking for a new CRM solution.', 1, 1),
('Jane', 'Smith', 'jane.smith@example.com', '555-5678', 'Tech Innovators', 'CEO', 
 'Interested in a demo.', 2, 2),
('Alice', 'Brown', 'alice.brown@example.com', '555-8765', 'Brown Enterprises', 'CTO', 
 'We need a scalable cloud solution.', 3, 3);
```