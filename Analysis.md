
## 1. Find the total number of rows in each table of the schema?

### Alternative 1:
**Number of Rows after ignoring the Null Rows**

```
SELECT COUNT(*) AS "Number of Rows in Movie Table"
FROM movie;
```
> 7997

```
SELECT COUNT(*) AS "Number of Rows in Genre Table"
FROM genre;
```
> 14662


```

SELECT COUNT(*) AS "Number of Rows in director_mapping Table"
FROM director_mapping;
```
> 3867

```
SELECT COUNT(*) AS "Number of Rows in role_mapping Table"
FROM role_mapping;
```
> 15615


```

SELECT COUNT(*) AS "Number of Rows in names Table"
FROM names;
```
> 25735


```

SELECT COUNT(*) AS "Number of Rows in Ratings Table"
FROM ratings;
```
> 7997


### Alternative 2:
**Rows count inclusive of Null Rows:**

```
SELECT table_name, table_rows
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'imdb';
```
**ANSWER:**

>
>| 	 TABLE_NAME 	 | 	Tables_in_imdb	 |
>| 	----------- 	 | 	----------- 	 |
>| 	director_mapping	 | 	3867	 |
>| 	genre	 | 	14662	 |
>| 	movie	 | 	8519	 |
>| 	names	 | 	23714	 |
>| 	ratings	 | 	8230	 |
>| 	role_mapping	 | 	15173	 |


***
***
***

## 2. Which columns in the movie table have null values?



***

### Alternative 1:

```
SELECT
	SUM(CASE WHEN m.id IS NULL THEN 1 ELSE 0 END ) AS id_null,
	SUM(CASE WHEN m.title IS NULL THEN 1 ELSE 0 END ) AS title_null,
	SUM(CASE WHEN m.year IS NULL THEN 1 ELSE 0 END ) AS year_null,
	SUM(CASE WHEN m.date_published IS NULL THEN 1 ELSE 0 END ) AS date_null,
	SUM(CASE WHEN m.duration IS NULL THEN 1 ELSE 0 END ) AS duration_null,
	SUM(CASE WHEN m.country IS NULL THEN 1 ELSE 0 END ) AS country_null,
	SUM(CASE WHEN m.worlwide_gross_income IS NULL THEN 1 ELSE 0 END ) AS world_null,
	SUM(CASE WHEN m.languages IS NULL THEN 1 ELSE 0 END ) AS language_null,
	SUM(CASE WHEN m.production_company IS NULL THEN 1 ELSE 0 END ) AS production_null
FROM movie AS m;
```

>| 	id_null	| 	title_null	| 	year_null	| 	date_null	| 	duration_null	| 	country_null	| 	world_null	| 	language_null	| 	production_null	| 
>| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 
>| 	0	| 	0	| 	0	| 	0	| 	0	| 	20	| 	3724	| 	194	| 	528	| 



***


### Alternative 2:

```
SELECT 
	(select count(*) from movie where id is NULL) as id_null,
	(select count(*) from movie where title is NULL) as title_null,
	(select count(*) from movie where year is NULL) as year_null,
	(select count(*) from movie where date_published is NULL) as date_published_null,
	(select count(*) from movie where duration is NULL) as duration_null,
	(select count(*) from movie where country is NULL) as country_null,
	(select count(*) from movie where worlwide_gross_income is NULL) as worldwide_gross_income_null,
	(select count(*) from movie where languages is NULL) as laguages_null,
	(select count(*) from movie where production_company is NULL) as production_company_null
;
```


>| 	id_null	| 	title_null	| 	year_null	| 	date_null	| 	duration_null	| 	country_null	| 	world_null	| 	language_null	| 	production_null	| 
>| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 	----------- 	| 
>| 	0	| 	0	| 	0	| 	0	| 	0	| 	20	| 	3724	| 	194	| 	528	| 


***
***
***

## 3.1. Find the total number of movies released each year?


***

### Movies per year:

```
select year, count(id) as "number_of_movies"
from movie
group by year
order by year;
```


***
## 3.2. Find the total number of movies released each year?



### Movies Per Month

```
SELECT month(date_published) as "Month", count(id) as "number_of_movies"
FROM movie
GROUP BY Month
ORDER BY Month;
```




***
***
***



## 4.1 Find the count of Indian Movies.

### Code:

```
SELECT count(id) as "Indian Movies"
from movie
where country like "%INDIA%";
```

***

## 4.2 Find the count of Movies from USA

### Code:

```
SELECT count(id) as "Movies from USA"
from movie
where country like "%USA%";
```

***

## 4.3 Find the count of Movies which are either from India or USA

### Code:

```
SELECT count(id) as "Movies count from USA and India"
FROM movie
WHERE (country like "%USA%" OR country like "%INDIA%")
;
```

***

## 4.4 Find the count of Movies that are either from India or USA and released in 2019.

### Code:

```
SELECT count(id) as "Movies count from USA and India in 2019"
FROM movie
WHERE (country like "%USA%" OR country like "%INDIA%") AND (YEAR = 2019)
;
```
> 1059


***
***
***


## 5. Find the unique list of the genres present in the data set?

### 

```
SELECT genre
FROM genre
GROUP BY genre;
```

***
***
***

## 6.1 Find the movies count for each Genre.

### Answer:

```
SELECT Genre, count(movie_id) as "Movies_Count"
FROM Genre
Group by Genre
Order by Movies_count desc;

```

***


## 6.2 Find the Genre with the Maximum number of movies.

### Answer:

```
SELECT Genre, count(movie_id) as "Movies_Count"
FROM Genre
Group by Genre
Order by Movies_count desc
Limit 1;

```

***


## 6.3 Find the Genre with Minimum number of movies.

### Answer:

```
SELECT Genre, count(movie_id) as "Movies_Count"
FROM Genre
Group by Genre
Order by Movies_count ASC
Limit 1;

```


***


## 6.4 Find the Top-3 Genre with the Maximum number of movies.

### Answer:

```
SELECT Genre, count(movie_id) as "Movies_Count"
FROM Genre
Group by Genre
Order by Movies_count desc
Limit 3;

```


***


## 6.4 Find the Movies count for Action Genre.

### Answer:

```
SELECT Genre, count(movie_id) as "Movies_Count"
FROM Genre
Group by Genre
having Genre = "ACTION";

```

***


## 6.5 Find the Genre count for Each Movie.

### Answer:

```
SELECT g.movie_id, m.Title, count(g.movie_id)  AS genre_count
FROM genre as g
    inner join movie as m
    on g.movie_id = m.id
GROUP BY g.movie_id
ORDER BY count(g.movie_id) desc;

```

## 6.6 Find the List of Indian Movies that belongs to 3 genre.

### Answer:

```
SELECT g.movie_id, m.Title, count(g.movie_id)  AS genre_count
FROM genre as g
    inner join movie as m
    on g.movie_id = m.id
WHERE country like "%INDIA%"
GROUP BY g.movie_id
HAVING count(g.genre)=3;

```

## 6.7 Longest Indian movie tagged with 3 genre.

### Answer:

```
SELECT g.movie_id, m.Title, duration,count(g.movie_id)  AS genre_count
	FROM genre as g
    inner join movie as m
    on g.movie_id = m.id
    where country like "%INDIA%" 
	GROUP BY g.movie_id
    HAVING count(g.genre)=3
    order by duration desc
    limit 1;

```
> 'tt6200656', 'Kammara Sambhavam', '182', '3'

## 6.8 Which genres are tagged with 'Kammara Sambhavam' movie.

### Answer:

```
SELECT g.genre
	FROM genre as g
    inner join movie as m
    on g.movie_id = m.id
    where m.Title like 'Kammara Sambhavam';

```
> # genre
> Action
> Comedy
> Drama



***
***
***


## 7.1. How many movies belong to only one genre?

### Approach:

> Create a list of Movies with a genre count

> Restrict the list to Genre count = 1

> Count the total number of rows


```
	SELECT movie_id, count(movie_id)  AS genre_count
	FROM genre
	GROUP BY movie_id;
```

```
	SELECT movie_id, count(movie_id)  AS genre_count
	FROM genre
	GROUP BY movie_id
	HAVING count(genre)=1;
```

```
With one_genre_movies as
	(
	SELECT movie_id, count(movie_id)  AS genre_count
	FROM genre
	GROUP BY movie_id
	HAVING count(genre)=1
    )
    select count(*)
    from one_genre_movies;

```
> > 3289

***
***

## 7.2. How many movies belong to two genres?

### Approach:


```
With two_genre_movies as
	(
	SELECT movie_id, count(movie_id)  AS genre_count
	FROM genre
	GROUP BY movie_id
	HAVING count(genre)=2
    )
    select count(*)
    from two_genre_movies;

```
> > 2751


***
***

## 7.3. How many movies belong to three genres?

### Approach:


```
With three_genre_movies as
	(
	SELECT movie_id, count(movie_id)  AS genre_count
	FROM genre
	GROUP BY movie_id
	HAVING count(genre)=3
    )
    select count(*)
    from three_genre_movies;

```
> > 1957


***
***
***

## 8.1. What is the average duration of movies in each genre?

### Answer
```
Select g.genre, avg(m.duration) as Average_Duration,
From Movie m
INNER JOIN Genre g
ON m.id = g.movie_id
GROUP BY g.genre;

```
***


## 8.2. Rank the Genre by the average duration of movies in each genre.

### Answer

```
Select g.genre, avg(m.duration) as Average_Duration, row_number() over(order by avg(m.duration) desc) as Ranking
From Movie m
INNER JOIN Genre g
ON m.id = g.movie_id
GROUP BY g.genre
Order by Average_Duration desc
;

```

***
***
***

## 9. What is the rank of the ‘thriller’ genre of movies among all the genres in terms of the number of movies produced?

#### Answer:

```
SELECT genre, count(id) AS Movie_count, 
	RANK() OVER (ORDER BY count(id) DESC) AS Genre_rank
FROM movie AS m
INNER JOIN genre AS g
	ON m.id=g.movie_id
GROUP BY genre;

```

***
***
***


## 10.  Find the minimum and maximum values in each column of the rating table except the movie_id column?

```

SELECT 
    MIN(avg_rating) AS min_avg_rating,
    MAX(avg_rating) AS max_avg_rating,
    MIN(total_votes) AS min_total_votes,
    MAX(total_votes) AS max_total_votes,
    MIN(median_rating) AS min_median_rating,
    MAX(median_rating) AS max_median_rating
FROM ratings;

```

***