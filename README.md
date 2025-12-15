# NoSQL Data Analysis with MongoDB – Master’s Coursework

This repository contains a NoSQL assignment completed during my Master’s program, focused on **working with document-based databases using MongoDB**.

The project reflects my **hands-on practice with MongoDB fundamentals**, including data ingestion, document updates, and analytical queries using the Aggregation Framework on a real dataset of movies.

---

## 📁 Dataset Overview

The work is based on a JSON dataset imported into a MongoDB collection called **`movies`**, where each document represents a film and includes fields such as:

- Title and release year
- Cast (array of actors)
- Genres (array of categories)

The dataset is used to practice **data exploration, data cleaning, and analytical querying** in a NoSQL context.

---

## 📊 Assignment Scope

The tasks covered in this assignment include:

- Importing JSON data into MongoDB
- Basic data exploration using `find()` and `count()`
- Inserting and deleting individual documents
- Identifying and correcting **data quality issues**:
  - Removing erroneous actor values (e.g. `"and"`)
  - Handling empty arrays in `cast` and `genres`
- Updating documents while preserving array structures
- Extracting summary information such as:
  - Most recent year in the dataset
  - Number of movies released in specific time ranges or decades
- Identifying years with the highest and lowest number of movie releases

---

## 🔄 Aggregation & Derived Collections

The project makes extensive use of the **MongoDB Aggregation Framework**, including:

- `$match`, `$group`, `$project`, `$sort`, `$limit`
- `$unwind` to normalize array fields
- `$out` to create new collections from aggregation results

From the original `movies` collection, two additional collections are generated:

- **`actors`** – One document per actor–movie relationship  
- **`genres`** – One document per genre–movie relationship  

These collections are then used to perform further analysis, such as:

- Actors with the highest number of movies
- Movies with the largest cast
- Actors with the longest careers (based on first and last appearance year)
- Most frequent genres by decade
- Actors with the widest genre diversity
- Movies that have been remade across multiple years

---

## 🧠 MongoDB Concepts Practiced

- Document-oriented data modeling
- Array manipulation with `$pull`, `$set`, and `$unwind`
- Data cleaning without deleting documents
- Aggregation pipelines for analytical queries
- Creating derived collections for further analysis
- Time-based analysis using computed decades

---

## 🛠️ Tools & Technologies

- **MongoDB**
  - CRUD operations
  - Aggregation Framework
  - Collection creation via `$out`

- **NoSQL document databases**
  - Working with flexible schemas and nested arrays

---

## 💡 Learning Outcomes

This project helped me:

- Become more comfortable working with **NoSQL databases**
- Understand the differences between **relational and document-based models**
- Practice **data cleaning and transformation** directly at the database level
- Use MongoDB not only for storage, but also for **basic analytical workflows**

The focus of the assignment is educational, prioritizing correctness and understanding of MongoDB operations rather than performance optimization or production design.

---

## 📄 Repository Contents

- `CODIGO_NOSQL_JOSE_FILGUEIRA_ORGE.txt` – MongoDB queries and aggregation pipelines  
- `TAREA_NOSQL_JOSE_FILGUEIRA_ORGE.pdf` – Assignment description and execution evidence  

---

## 👤 Author

**Jose Filgueira Orge**  
Master’s student in Data Science / Analytics  
