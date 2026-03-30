# NoSQL Business Search System

## Overview

This project implements a simple business search system using a NoSQL database. It supports searching businesses by city and filtering businesses based on location and category.

The goal of this project is to demonstrate how to work with NoSQL data, perform queries, and process real-world data using Python.

---

## Features

* Search businesses by city
* Filter businesses by:

  * Categories (e.g., Restaurants, Buffets)
  * Geographic distance (based on latitude and longitude)
* Export query results to text files
* Compute distance using geographic coordinates (Haversine formula)

---

## Tech Stack

* Python
* UnQLite (NoSQL database)
* Data processing and file handling

---

## Project Structure

```
nosql-business-search/
├── business_search_nosql.ipynb
├── sample.db
├── requirements.txt
└── README.md
```

---

## How to Run

### 1. Install dependencies

```
pip install -r requirements.txt
```

### 2. Open the notebook

You can run the project using:

* Jupyter Notebook
* VS Code / Cursor

### 3. Run all cells

The notebook will:

* Load the database
* Execute search functions
* Generate output files

---

## Example Usage

### Search by City

```
FindBusinessBasedOnCity('Tempe', 'output_city.txt', data)
```

### Search by Location

```
FindBusinessBasedOnLocation(
    ['Buffets'],
    [33.3482589, -111.9088346],
    10,
    'output_loc.txt',
    data
)
```

---

## Key Takeaways

* Developed business query features using a NoSQL database (UnQLite)
* Implemented multi-condition filtering (city, category, distance)
* Applied geographic distance calculations for location-based search
* Generated structured outputs for query results

---

## Data

The dataset (`sample.db`) is provided as part of a course project and is used for educational purposes only.

---

## Notes

This project is implemented as part of a coursework assignment and focuses on demonstrating data querying and processing concepts rather than production-level system design.


