### Steps to follow before creating the table:

* Download the IMDb dataset. And try to understanding every table and its importance.
* Understand the ERD and the table details. Study them carefully and understand the relationships between the table.
* Inspect each table given in the subsequent tabs and understand the features associated with each of them.
* Draft your table with the correct Data Type and Constraints in a paper or note file.
* Open your MySQL Workbench and start writing the DDL and DML commands to create the database.

# Create Table

For this project we need a total of 6 tables:

| Table Number      	| Tables_in_imdb      |
| ----------- 	| -----------      |
| 1      	| director_mapping      |
| 2      	| genre      |
| 3	| movie      |
| 4	| names      |
| 5	| ratings      |
| 6	| role_mapping      |


### 1. Create Table Movie
```
CREATE TABLE movie (
  id VARCHAR(10) NOT NULL primary key,
  title VARCHAR(200) DEFAULT NULL,
  year INT DEFAULT NULL,
  date_published DATE DEFAULT null,
  duration INT,
  country VARCHAR(250),
  worlwide_gross_income VARCHAR(30),
  languages VARCHAR(200),
  production_company VARCHAR(200)
);

```


### 2. Create Table Genre
```
CREATE TABLE genre (
	movie_id VARCHAR(10),
        genre VARCHAR(20),
	PRIMARY KEY (movie_id, genre)
);
```

### 3. Create Table director_mapping
```
CREATE TABLE director_mapping (
	movie_id VARCHAR(10),
        name_id VARCHAR(10),
	PRIMARY KEY (movie_id, name_id)
);
***


```
### 4. Create Table role_mapping
```
CREATE TABLE role_mapping (
	movie_id VARCHAR(10) NOT NULL,
        name_id VARCHAR(10) NOT NULL,
        category VARCHAR(10),
	PRIMARY KEY (movie_id, name_id)
);

```

***


### 5. Create Table names
```
CREATE TABLE names (
  id varchar(10) NOT NULL,
  name varchar(100) DEFAULT NULL,
  height int DEFAULT NULL,
  date_of_birth date DEFAULT null,
  known_for_movies varchar(100),
  PRIMARY KEY (id)
);
```


***

### 6. Create Table ratings
```
CREATE TABLE ratings (
	movie_id VARCHAR(10) NOT NULL,
	avg_rating DECIMAL(3,1),
	total_votes INT,
	median_rating INT,
        PRIMARY KEY (movie_id)
);

```
***

Now, Run `show tables;` to ensure that all the six tables are created.
