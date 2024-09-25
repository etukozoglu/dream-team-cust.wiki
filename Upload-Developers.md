It is necessary to create a feature that allows customers to upload a csv file containing information about the developers.

### Database design and modeling

#### Entity : developer

| Attribut | Type | Length/precision | Compulsory | Example |
| --- | --- | --- | --- | --- | 
| **Firstname** | Texte | 200 | Oui | Katherine |
| **Lastname** | Texte | 2000 | Oui | Johnson |
| **Internal Number** | Texte | 10 | Oui| ID002 |
| **email** | Texte | 100 | Oui | katherine.johnson@example.com |

### Conceptual Data Model (MCD)
![image](https://github.com/user-attachments/assets/809b5a12-40d7-443a-9d38-6b708e82c399)


### Physical Data Model (MPD)
```sql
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


### Database implementation DDL script
```sql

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
