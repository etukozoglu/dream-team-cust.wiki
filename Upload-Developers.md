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
![image](https://github.com/user-attachments/assets/3a76cd7a-a898-4c1b-9a46-7116cee5a40d)


### Physical Data Model (MPD)
```sql
CREATE TABLE t_developers (
    first_name VARCHAR(200) NOT NULL,
    last_name VARCHAR(200) NOT NULL,
    unique_identifier VARCHAR(10) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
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
