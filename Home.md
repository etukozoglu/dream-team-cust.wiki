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
| company size | Texte | 2000 | oui | XXXX |
| role | Texte | 41 | Non | XXXX |
| message | texte | 2000 | Oui | Bonjour, je souhaiterais plus d'information sur le concept Dream Team. J'ai potentiellement des équipes de développeurs à intégrer dans votre outils. Cordialement, Alice Brown (Chapter Manager) |

#### Entité : team size

| Attribut | Type | Longueur/précision | Obligatoire | Exemples |
| --- | --- | --- | --- | --- | 
| number of developers| Texte | 50 | Oui | XXXX|

#### Entité : company size

| Attribut | Type | Longueur/précision | Obligatoire | Exemples |
| --- | --- | --- | --- | --- | 
| company size range| Texte | 50 | Oui | XXXX|

### Modèle Conceptuel des Données (MCD)
![mcd](https://github.com/user-attachments/assets/59b0960a-51cc-4604-9893-60904445e0b1)


### Modèle Logique des Données Relationnel (MLD-R)
![mld](https://github.com/user-attachments/assets/d12b8b3f-e98a-4f1d-9a3f-a1349290b4f2)

### Modèle Physique des Données (MPD)
```sql
CREATE TABLE t_categories (
   category_name VARCHAR(100),
   CONSTRAINT t_categories_pkey PRIMARY KEY (category_name)
);

CREATE TABLE t_spots (
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(41),
   category_name VARCHAR(100),
   CONSTRAINT t_spots_pkey PRIMARY KEY (spot_name, spot_lat, spot_lng),
   CONSTRAINT t_spots_categories_fkey FOREIGN KEY (category_name) REFERENCES t_categories(category_name) 
);
```

## Implémentation de la base de données

### Script DDL de mise en place de la base de données
```sql
DROP TABLE IF EXISTS t_spots;
DROP TABLE IF EXISTS t_categories;

CREATE TABLE t_categories (
   id_category INT GENERATED ALWAYS AS IDENTITY,
   category_name VARCHAR(100) NOT NULL,
   CONSTRAINT t_categories_pkey PRIMARY KEY (id_category),
   CONSTRAINT t_categories_ukey UNIQUE (category_name)
);

CREATE TABLE t_spots (
	id_spot INT GENERATED ALWAYS AS IDENTITY,
	spot_name VARCHAR(200) NOT NULL,
	spot_lat DECIMAL(9,6) NOT NULL,
	spot_lng DECIMAL(9,6) NOT NULL,
	spot_desc VARCHAR(2000),
	spot_img VARCHAR(41),
	spot_category_id INT,
	CONSTRAINT t_spots_pkey PRIMARY KEY (id_spot),
	CONSTRAINT t_spots_ukey UNIQUE (spot_name, spot_lat, spot_lng),
	CONSTRAINT t_spots_categories_fkey 
		FOREIGN KEY (spot_category_id) 
		REFERENCES t_categories(id_category) 
);
```

### Script DML d'initialisation des données
```sql
DELETE FROM t_spots;

INSERT INTO t_spots (spot_name, spot_lat, spot_lng) VALUES 
 ('Tour Eiffel', 48.8584717, 2.2936171),
 ('Musée du Louvre', 48.8606111, 2.3350637);
```