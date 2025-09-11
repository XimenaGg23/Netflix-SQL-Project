# Netflix-SQL-Project
SQL project answers based on the Netflix-style database eschema
Final Project: Queries
--
##Question 1
#Prompt:**
Who is the actor?actress that has participated in the largest number of series?

**Answer:**
'''sql
SELECT actor_id, COUNT(serie_id) AS number_of_series
FROM Actuaciones
GROUP BY actor_id
ORDER BY numebr_of_series DESC
LIMIT 1; 
Expected result:
|Actor_id| Number_of_series|
|--------|-----------------|
|   18   |        2        |

### Question 2
**Prompt:**
Which series has the highest average IMDB rating?
**Answer:**
SELECT serie_id, AVG(rating_imdb) AS rating_promedio
FROM episodios
GROUP BY serie_id
ORDER BY rating_promedio DESC
LIMIT 1;
Expected result:
|serie_id| rating_promedio|
|--------|----------------|
|    8   |      9.2727    |

### Question 3
**Promt:**
Which episode has the longest duration?
**Answer:**
SELECT * FROM episodios
ORDER BY duracion DESC
LIMIT 1;
Expected result:
|episodio_id|          Title           | duration | 
|-----------|--------------------------|----------|
|    119    |     The Sign of Three    |    93    |




