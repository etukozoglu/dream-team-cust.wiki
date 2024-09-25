It is necessary to create a feature that allows customers to upload a csv file containing information about the developers.

### Database design and modeling

#### Entity : developer

| Attribut | Type | Length/precision | Compulsory | Example |
| --- | --- | --- | --- | --- | 
| **First Name** | Texte | 200 | Oui | Katherine |
| **Last Name** | Texte | 200 | Oui | Johnson |
| **Internal Number** | Texte | 10 | Oui| ID002 |
| **e-mail** | Texte | 100 | Oui | katherine.johnson@example.com |

### Conceptual Data Model (MCD)
![Capture d’écran 2024-09-25 à 15 34 32](https://github.com/user-attachments/assets/db7b8dcb-f338-4fb7-bb97-37c73e0db5de)

### Logical model of relational data (MLD)
![image](https://github.com/user-attachments/assets/cffee8da-efad-422e-ab27-6a9b285f311d)



### Physical Data Model (MPD)
```sql
CREATE TABLE t_developers(
	internal_number VARCHAR(20) NOT NULL,
   	first_name VARCHAR(100) NOT NULL,
   	last_name VARCHAR(100) NOT NULL,
   	email VARCHAR(50) NOT NULL,
   	CONSTRAINT t_developers_pkey PRIMARY KEY (id_dev),
   	CONSTRAINT t_developers_ukey UNIQUE (internal_number)
);
```


### Database implementation DDL script
```sql
DROP TABLE IF EXISTS t_developers;

CREATE TABLE t_developers(
	id_dev INT GENERATED ALWAYS AS IDENTITY,
	internal_number VARCHAR(20) NOT NULL,
   	first_name VARCHAR(100) NOT NULL,
   	last_name VARCHAR(100) NOT NULL,
   	email VARCHAR(50) NOT NULL,
   	CONSTRAINT t_developers_pkey PRIMARY KEY (id_dev),
   	CONSTRAINT t_developers_ukey UNIQUE (internal_number)
);
```
### Data Initialization DML Script
The data will be initialized by the CSV file import
