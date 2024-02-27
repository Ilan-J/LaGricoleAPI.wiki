# Database

The database is currently MySQL or MariaDB.

TODO
- Write command to give user right to read `AUTO_INCREMENT` in system DB.

## Creation script

Creates the database and it's tables.

```sql
CREATE DATABASE db_la_gricole;

USE db_la_gricole;

DROP TABLE IF EXISTS employee;
DROP TABLE IF EXISTS department;
DROP TABLE IF EXISTS location;

CREATE TABLE location (
	pk_location	INT		AUTO_INCREMENT,
	city		VARCHAR(256)	NOT NULL,

	PRIMARY KEY(pk_location)
);

CREATE TABLE department (
	pk_department	INT		AUTO_INCREMENT,
	name		VARCHAR(64)	NOT NULL,

	PRIMARY KEY(pk_department)
);

CREATE TABLE employee (
	pk_employee	INT		AUTO_INCREMENT,
	lastname	VARCHAR(64)	NOT NULL,
	firstname	VARCHAR(64)	NOT NULL,
	phone		CHAR(10)	NOT NULL	DEFAULT "",
	cellphone	CHAR(10)	NOT NULL	DEFAULT "",
	email		VARCHAR(64)	NOT NULL,
	password	CHAR(64),
	fk_department	INT		NOT NULL,
	fk_location	INT		NOT NULL,

	PRIMARY KEY(pk_employee),
	FOREIGN KEY(fk_location)	REFERENCES	location(pk_location),
	FOREIGN KEY(fk_department)	REFERENCES	department(pk_department)
);
```

## DB user authentication & security

Creates the User to be used by the API.
Sets the rights of this User.

```sql
CREATE USER 'la_griculteur'@'%' IDENTIFIED BY '****';

GRANT SELECT, DELETE, INSERT, UPDATE ON `db_la_gricole`.* TO 'la_griculteur'@'%';
FLUSH PRIVILEGES;
```

## Population script

```sql
USE db_la_gricole;

INSERT INTO location	( city )
VALUES
( 'Paris'	),
( 'Nantes'	),
( 'Toulouse'	),
( 'Nice'	),
( 'Lille'	);

INSERT INTO department	( name )
VALUES
( 'Direction'		),
( 'Ressources Humaines'	),
( 'Comptabilité'	),
( 'Informatique'	);

INSERT INTO employee	( lastname, firstname, phone, cellphone, email, password, fk_location, fk_department )
VALUES
( 'Le Borgne',	'Philippe',	'0202424242',	'0666666666',	'philippe.leborgne@la-gricole.fr',	NULL,			1, 1 ),
( 'Martin',	'Martin',	'0202424242',	'',		'martin.martin@la-gricole.fr',		SHA2('admin', 256),	1, 4 ),
( 'Thomas',	'Didier',	'0202424242',	'',		'didier.thomas@la-gricole.fr',		NULL,			1, 3 );
```