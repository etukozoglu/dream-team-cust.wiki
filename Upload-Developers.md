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
-- Création de la table developers
CREATE TABLE developers (
    id SERIAL PRIMARY KEY,                            -- Clé primaire auto-incrémentée
    first_name VARCHAR(50) NOT NULL,                  -- Prénom du développeur (Non nul)
    last_name VARCHAR(50) NOT NULL,                   -- Nom du développeur (Non nul)
    unique_identifier VARCHAR(50) NOT NULL UNIQUE,    -- Identifiant unique pour chaque développeur (Non nul et Unique)
    email VARCHAR(100) NOT NULL UNIQUE,               -- Adresse email unique (Non nul et Unique)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,   -- Date de création du développeur
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP    -- Date de mise à jour du développeur
);

-- Index sur la colonne unique_identifier pour accélérer les recherches
CREATE INDEX idx_developer_unique_identifier ON developers (unique_identifier);

-- Index sur la colonne email pour améliorer les performances des requêtes
CREATE INDEX idx_developer_email ON developers (email);

```

