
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


## 5. Find the unique list of the genres present in the data set?

### 

```
SELECT genre
FROM genre
GROUP BY genre;
```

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
> genre
>> Action
>> Comedy
>> Drama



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
***

## 11. Which are the top 10 movies based on average rating?

```
SELECT title, avg_rating, 
	RANK() OVER (ORDER BY avg_rating DESC) AS movie_rank
FROM movie AS m
INNER JOIN ratings AS r
	ON m.id=r.movie_id
LIMIT 10;


```

***
***


## 12. Summarize the ratings table based on the movie counts by median ratings.

```
SELECT median_rating, count(movie_id) AS movie_count
FROM ratings
GROUP BY median_rating
ORDER BY median_rating;

```

***
***

## 13. Which production house has produced the most number of hit movies (average rating > 8)?

### Approach:
>>  Create list of production house with count of movies where average rating > 8 and Ranked over "Movies count"

>> Applied CTE to pull the production house with Rank = 1

```
WITH movie_rank as(
	SELECT production_company, count(id) AS movie_count,
		RANK() OVER( ORDER BY count(id) DESC) AS prod_company_rank
	FROM movie AS m 
	JOIN ratings AS r
		ON r.movie_id=m.id
	WHERE avg_rating>8 AND production_company IS NOT NULL
	GROUP BY production_company
) 
SELECT production_company 
FROM movie_rank
where prod_company_rank = 1;
```

>>>> NOTE: applied (production_company IS NOT NULL) as there are few movies without production house name

***
***

## 14. How many movies released in each genre during March 2017 in the USA had more than 1,000 votes?

```
SELECT  genre, count(m.id) AS movie_count
FROM movie m 
INNER JOIN ratings r 
		ON m.id=r.movie_id
	JOIN genre g 
		ON m.id=g.movie_id
WHERE 
    (total_votes > 1000) AND 
    (MONTH(date_published)= 3) AND 
    (m.year=2017) AND 
    (m.country LIKE '%USA%')
GROUP BY genre
ORDER BY 2 DESC;
```

***
***

## 15. Find movies of each genre that start with the word ‘The’ and which have an average rating > 8?


```
SELECT title, avg_rating, genre
FROM movie AS m
	INNER JOIN genre AS g
		ON g.movie_id=m.id
	INNER JOIN ratings AS r 
		ON r.movie_id=m.id
WHERE avg_rating>8 AND title LIKE 'the%'
ORDER BY Genre;
```

***
***

## 16. Of the movies released between 1 April 2018 and 1 April 2019, how many were given a median rating of 8?

```
SELECT count(id) as movie_count_with_median_rating_of_8
FROM movie as m
	INNER JOIN ratings as r
	ON r.movie_id=m.id
WHERE (median_rating=8) AND (date_published BETWEEN '2018-04-01' AND '2019-04-01');
```

***
***

## 17. Do German movies get more votes than Italian movies? 

```
SELECT country, sum(total_votes) AS votes_count
FROM movie as m 
	INNER JOIN ratings as r
		ON r.movie_id=m.id
WHERE country = 'germany' OR country = 'italy'
GROUP BY country;
```
***
***


## Q18. Which columns in the names table have null values?

```
SELECT 
	sum(CASE WHEN name IS NULL THEN 1 ELSE 0 END) as name_nulls,
	sum(CASE WHEN height IS NULL THEN 1 ELSE 0 END) as height_nulls,
	sum(CASE WHEN date_of_birth IS NULL THEN 1 ELSE 0 END) as date_of_birth_nulls,
    sum(CASE WHEN known_for_movies IS NULL THEN 1 ELSE 0 END) as known_for_movies_nulls
FROM names;

```

***
***

## 19. Who are the top three directors in the top three genres whose movies have an average rating > 8?

### Approach:

#### Step 1:

Pull the Top three Genre by Movie count where avg_rating > 8

```
	SELECT genre, count(g.movie_id) as movie_counts
	FROM genre as g
		INNER JOIN ratings as r 
			ON r.movie_id=g.movie_id
	WHERE avg_rating>8
	GROUP BY genre
	ORDER BY count(g.movie_id) DESC
	LIMIT 3;
```

#### Step 2:

Pull the Directors with Movie count where avg_rating > 8

```
	SELECT n.name as director_name, 
		count(g.movie_id) as movie_count
	FROM names n
	INNER JOIN director_mapping as d
		ON n.id=d.name_id
	INNER JOIN genre as g
		ON d.movie_id=g.movie_id
	INNER JOIN ratings as r
		ON r.movie_id=g.movie_id
		
	-- top_3_genres
	WHERE 
	-- g.genre IN (top_3_genres.genre) AND 
	avg_rating> 8           
	GROUP BY director_name
	ORDER BY movie_count DESC;

```


#### Step 3:

Keeping "top_3_genres" as CTE, restrict the 2nd code to avg_rating > 8 and directors of top_3_genre

```
WITH top_3_genres aS 
	(
		SELECT genre, count(g.movie_id) as movie_counts
		FROM genre as g
			INNER JOIN ratings as r 
				ON r.movie_id=g.movie_id
		WHERE avg_rating > 8
		GROUP BY genre
		ORDER BY count(g.movie_id) DESC
		LIMIT 3
	)    
SELECT n.name as director_name, count(g.movie_id) as movie_count
FROM names n
	INNER JOIN director_mapping as d
		ON n.id=d.name_id
	INNER JOIN genre as g
		ON d.movie_id=g.movie_id
	INNER JOIN ratings as r
		ON r.movie_id=g.movie_id, top_3_genres
WHERE 
	g.genre IN (top_3_genres.genre)
	AND avg_rating> 8           
GROUP BY director_name
ORDER BY movie_count DESC
limit 3;
```

***
***
***

## Trying Row_Number() function:

```
Select * from names;

select
		G.Genre,
		N.NAME as director,
		count(distinct G.Movie_ID) as "Movie Count",
		row_number() over (partition by G.Genre order by count(distinct G.Movie_ID) desc) as "Row Number"

FROM
	Genre as G
	Inner Join Movie as M
	on 	G.movie_id = M.ID

	inner Join director_mapping as D
    ON D.Movie_ID = M.ID
    
    Inner Join Names as N
    ON N.ID = D.Name_ID
    
    Inner Join Ratings as R
    ON R.Movie_ID = M.ID
    
    where avg_rating > 8
    
    group by n.name, genre
    order by count(distinct G.Movie_ID) desc
    ;
    
```

***
***

## 20. Who are the top two actors whose movies have a median rating >= 8?


```
SELECT n.name as actor_name, count(r.movie_id) as movie_count
FROM role_mapping as rm
INNER JOIN names as n
	ON rm.name_id=n.id
INNER JOIN ratings as r
	ON rm.movie_id=r.movie_id
WHERE r.median_rating>=8 AND rm.category LIKE 'actor'
GROUP BY name
ORDER BY movie_count DESC
Limit 2;
```


***
***

## 21. Which are the top three production houses based on the number of votes received by their movies?

```
SELECT production_company, total_votes as vote_count
FROM movie as m 
INNER JOIN ratings as r 
	ON m.id=r.movie_id
GROUP BY production_company
order by vote_count desc
LIMIT 3;


```

***
***

## 22. Rank actors with movies released in India based on their average ratings. Which actor is at the top of the list?
-- Note: The actor should have acted in at least five Indian movies. 

### ALTERNTIVE 1 (Using Rank Window Function):
```
        SELECT
		n.name as actor_name,
		sum( total_votes) as total_votes, 
		count(r.movie_id) as movie_count, 	
		round(sum(avg_rating*total_votes)/sum(total_votes),2) as actor_avg_rating,
                row_number() over(order by round(sum(avg_rating*total_votes)/sum(total_votes),2) desc, count(r.movie_id) desc)

	FROM movie as  m
	INNER JOIN ratings as r 
		ON m.id=r.movie_id
	INNER JOIN role_mapping as rm 
		ON m.id=rm.movie_id
	INNER JOIN names as n
		ON rm.name_id=n.id

	WHERE country LIKE 'India' AND category ='actor'

	GROUP BY name

        HAVING movie_count > 4
;

```


#### ALTERNATIVE 2 (Using CTE):

```
With Top_Actors as (
	SELECT
			n.name as actor_name,
			sum( total_votes) as total_votes, 
			count(r.movie_id) as movie_count, 	
			round(sum(avg_rating*total_votes)/sum(total_votes),2) as actor_avg_rating
	FROM movie as  m
	INNER JOIN ratings as r 
		ON m.id=r.movie_id
	INNER JOIN role_mapping as rm 
		ON m.id=rm.movie_id
	INNER JOIN names as n
		ON rm.name_id=n.id
	WHERE country LIKE 'India' AND category ='actor'
	GROUP BY name
    HAVING movie_count > 4
    )
Select *,
    row_number() over( order by actor_avg_rating desc, movie_count desc)
FROM Top_Actors
;

```

***
***


## 23.Find out the top five actresses in Hindi movies released in India based on their average ratings? 
-- Note: The actresses should have acted in at least three Indian movies. 

```
WITH hindi_actress_rank as
	(
	SELECT
		n.name as actress_name,
		sum( total_votes) as total_votes, 
		count(r.movie_id) as movie_count, 	
		round(sum(avg_rating*total_votes)/sum(total_votes),2) as actress_avg_rating
	FROM movie as  m
	INNER JOIN ratings as r 
		ON m.id=r.movie_id
	INNER JOIN role_mapping as rm 
		ON m.id=rm.movie_id
	INNER JOIN names as n
		ON rm.name_id=n.id
	WHERE country LIKE 'India' AND category ='actress' AND languages='hindi'
	GROUP BY name
	)
SELECT * , 	
	RANK () OVER (ORDER BY actress_avg_rating DESC,total_votes DESC) AS actress_rank
FROM hindi_actress_rank
WHERE movie_count>=3;


```

***
***

## 24. Select thriller movies as per avg rating and classify them in the following category: 

> Rating > 8: Superhit movies

> Rating between 7 and 8: Hit movies

> Rating between 5 and 7: One-time-watch movies

> Rating < 5: Flop movies

--------------------------------------------------------------------------------------------*/

```
SELECT 
	title,
	CASE 
		WHEN avg_rating>8 THEN 'Superhit Movie' 
		WHEN avg_rating>7 THEN 'Hit Movie'
		WHEN avg_rating >5 THEN 'One-time-watch Movie' 
		ELSE 'Flop Movie'
	END AS movie_category
FROM movie as m 
INNER JOIN  genre as g
	ON m.id=g.movie_id
INNER JOIN ratings as r 
	ON m.id=r.movie_id
WHERE genre ='thriller';

```

***
***
