It is necessary to create a feature that allows customers to upload a csv file containing information about the developers.

### Database design and modeling

#### Entity : developer

| Attribut | Type | Length/precision | Compulsory | Example |
| --- | --- | --- | --- | --- | 
| **Firstname** | Texte | 200 | Oui | Katherine |
| **Lastname** | Texte | 2000 | Oui | Johnson |
| **unique_identifier** | Texte | 10 | Oui| ID002 |
| **email** | email | 100 | Oui | katherine.johnson@example.com |

### Conceptual Data Model (MCD)
<img width="204" alt="Capture d’écran 2024-09-25 à 10 29 30" src="https://github.com/user-attachments/assets/b52caa69-232a-4e3e-976b-40a66f2dd289">

### Physical Data Model (MPD)
```sql
CREATE TABLE developers (
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    unique_identifier VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
);
```


### Database implementation DDL script
```sql

CREATE TABLE developers (
    id SERIAL PRIMARY KEY,                            
    first_name VARCHAR(50) NOT NULL,                  
    last_name VARCHAR(50) NOT NULL,                   
    unique_identifier VARCHAR(50) NOT NULL UNIQUE,    
    email VARCHAR(100) NOT NULL UNIQUE,               
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,   
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP    
);


CREATE INDEX idx_developer_unique_identifier ON developers (unique_identifier);


CREATE INDEX idx_developer_email ON developers (email);

```

