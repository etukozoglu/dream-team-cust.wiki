# Projet Dream Team

Le projet Dream Team permet de mettre en contact des développeurs et des projets d'entreprises.

## Principales fonctionnalités
- Créer un compte (Utilisateur non enregistré)
- Remplir un formulaire de demande de devis

## Acteurs (rôles)
- Utilisateur non enregistré : un manager/RH qui n'a pas encore créé de compte qui demande des renseignements/devis sur la possibilité de faire entrer une flotte de développeurs dans Dream Team 


## Divers
- Persona : manager/RH
- Benchmark, SWOT, MOSCOW
- Gestion de projet
- A partir du moment où des fonctionnalités sont détaillées : maquettes, charte graphique, typo

## Conception et modélisation de la base de données

### Dictionnaire des données

#### Entité : consumer

| Attribut | Type | Longueur/précision | Obligatoire | Exemple |
| --- | --- | --- | --- | --- | 
| firstname | Texte | 200 | Oui | Alice |
| lastname | Texte | 200 | Oui | Brown |
| email | Texte | 200 | Oui | alice.brown@jolimail.io |
| role | Texte | 41 | Non | chapter manager |
| message | texte | 2000 | Oui | Bonjour, je souhaiterais plus d'information sur le concept Dream Team. J'ai potentiellement des équipes de développeurs à intégrer dans votre outils. Cordialement, Alice Brown (Chapter Manager) |

#### Entité : team size

| Attribut | Type | Longueur/précision | Obligatoire | Exemples |
| --- | --- | --- | --- | --- | 
| number of developers| Texte | 50 | Oui | Less than 200|

#### Entité : company size

| Attribut | Type | Longueur/précision | Obligatoire | Exemples |
| --- | --- | --- | --- | --- | 
| company size range| Texte | 50 | Oui | From 1000 to 10000|

### Modèle Conceptuel des Données (MCD)
![mcd](https://github.com/user-attachments/assets/59b0960a-51cc-4604-9893-60904445e0b1)


### Modèle Logique des Données Relationnel (MLD-R)
![mld](https://github.com/user-attachments/assets/d12b8b3f-e98a-4f1d-9a3f-a1349290b4f2)

### Modèle Physique des Données (MPD)
```sql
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
    CONSTRAINT t_customers_t_team_sizes_fkey FOREIGN KEY (team_size_id) 
		REFERENCES t_team_sizes(team_size_id),
	CONSTRAINT t_customers_t_company_sizes_fkey FOREIGN KEY (company_size_id) 
		REFERENCES t_company_sizes(company_size_id)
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

## Implémentation de la base de données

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
    CONSTRAINT t_customers_t_team_sizes_fkey FOREIGN KEY (team_size_id) 
		REFERENCES t_team_sizes(team_size_id),
	CONSTRAINT t_customers_t_company_sizes_fkey FOREIGN KEY (company_size_id) 
		REFERENCES t_company_sizes(company_size_id)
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

### Script DML d'initialisation des données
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