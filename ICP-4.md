# Lesson Plan4: Hive: Hadoop Dependent Query Based NoSQL Database Hive

<b> To perform queries in hive</b>

![image](https://user-images.githubusercontent.com/60225428/108287626-b270ee80-7150-11eb-8837-f97c67d9eabb.png)

## 1. Use Case based on Petrol or hotel_bookings data.
### Create Hive Tables and Perform Queries for Use Case based on Petrol or hotel_bookings data. For Petrol, see the slides for details or you may try your own queries using hotel_bookings data
![image](https://user-images.githubusercontent.com/60225428/108287718-de8c6f80-7150-11eb-8075-c49425ce1a9d.png)

### Load the data into the table

![image](https://user-images.githubusercontent.com/60225428/108287829-0ed40e00-7151-11eb-83dc-b7e299a88b5d.png)

### Fetch all details from table

![image](https://user-images.githubusercontent.com/60225428/108288128-af2a3280-7151-11eb-9daa-517ae5bb3ad6.png)

### Amount of petrol sold by each distributor in an year.

![image](https://user-images.githubusercontent.com/60225428/108288188-c701b680-7151-11eb-9334-14dd407b9b76.png)

### Top 10 users who sell high amount of petrol

![image](https://user-images.githubusercontent.com/60225428/108288270-eb5d9300-7151-11eb-9415-a3acd9134a16.png)

### The people who sell least amount of petrol.

![image](https://user-images.githubusercontent.com/60225428/108288307-fe706300-7151-11eb-893b-4cbcde551f33.png)

### People who sell petrol with a volume difference of more than 500

![image](https://user-images.githubusercontent.com/78002737/108302416-8d3caa00-7169-11eb-9ba5-41acb3518f22.png)

### The people who sell least amount of petrol using "cluster by".

![image](https://user-images.githubusercontent.com/60225428/108288489-48594900-7152-11eb-929b-02ba296d7a01.png)

### The people who sell least amount of petrol using "distribute by".

![image](https://user-images.githubusercontent.com/60225428/108288530-5a3aec00-7152-11eb-916a-563f6a17f96b.png)

### The people who sell least amount of petrol using "sort by"

![image](https://user-images.githubusercontent.com/60225428/108288630-88b8c700-7152-11eb-8917-0b8b2c52610f.png)

## 2. Use Case based on Olympics Data
### Create Hive Tables and Perform Queries for Use Case based on Olympics Data.
![image](https://user-images.githubusercontent.com/60225428/108288847-f107a880-7152-11eb-8300-5e9d10180427.png)

### Loading the data into the olympics table

![image](https://user-images.githubusercontent.com/60225428/108288901-08469600-7153-11eb-8f50-ef7c521f64cb.png)

### Medals got by all the countries in swimming.

![image](https://user-images.githubusercontent.com/60225428/108288950-1d232980-7153-11eb-81c3-749415796475.png)

### Year wise medals won by India.

![image](https://user-images.githubusercontent.com/60225428/108288986-32985380-7153-11eb-9fde-abb984da84e7.png)

### Medals won by each country.

![image](https://user-images.githubusercontent.com/60225428/108289029-493eaa80-7153-11eb-8004-ea5d51a21d2e.png)

### Total gold medals won by each country.

![image](https://user-images.githubusercontent.com/60225428/108289106-65dae280-7153-11eb-924e-af05897c460b.png)

### Medals won every year in shooting.

![image](https://user-images.githubusercontent.com/60225428/108289140-7db26680-7153-11eb-81f1-5de751e1cee1.png)

## 3. Use Case based on Movielens dataset which has 3 datasets as movies, users and ratings
### Create 3 tables called movies, ratings and users. Load the data into tables.
### Create table movies.

![image](https://user-images.githubusercontent.com/60225428/108289351-e863a200-7153-11eb-9ee6-1fbd445a0eb7.png)

### loading into movies tables

![image](https://user-images.githubusercontent.com/60225428/108289424-fc0f0880-7153-11eb-8781-045ef01c447f.png)

### Create table ratings.

![image](https://user-images.githubusercontent.com/60225428/108289467-147f2300-7154-11eb-8a6f-d3cdce29ebc9.png)

### loading into ratings table

![image](https://user-images.githubusercontent.com/60225428/108289528-2f519780-7154-11eb-9135-6769c17c77b5.png)

### Create table users

![image](https://user-images.githubusercontent.com/60225428/108289616-54460a80-7154-11eb-860a-e64c8e2409cb.png)

### loading into users table

![image](https://user-images.githubusercontent.com/60225428/108289659-69229e00-7154-11eb-8fd3-788b9821f82c.png)

### List all movies with genre of movie is “Action” and “Drama”

![image](https://user-images.githubusercontent.com/60225428/108289691-7e97c800-7154-11eb-9693-ed537e10d09a.png)

### List movie ids of all movies with rating equal to 5.

![image](https://user-images.githubusercontent.com/60225428/108289732-94a58880-7154-11eb-8243-c63fd80f3a2a.png)
![image](https://user-images.githubusercontent.com/60225428/108289748-9ff8b400-7154-11eb-8dc2-de182c87b4e0.png)

### Find top 11 average rated "Action" movies with descending order of rating.

![image](https://user-images.githubusercontent.com/78002737/108302466-a5142e00-7169-11eb-9d2a-0b23b40e7421.png)
![image](https://user-images.githubusercontent.com/78002737/108302495-b65d3a80-7169-11eb-837a-6dd4604f35b7.png)