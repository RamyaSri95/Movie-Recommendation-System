# Movie Recommendation System (Python + Machine Learning)

## Project Overview

This project is a simple **Movie Recommendation System** built using Python and basic Machine Learning techniques.
It suggests movies similar to a given movie based on user ratings.

## Features

* Recommend movies based on similarity
* Uses user rating data for better suggestions
* Simple and beginner-friendly ML implementation
* Clean and easy-to-understand code

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn

## Dataset

This project uses the **MovieLens dataset**, which contains:

* Movie titles
* User ratings

Files used:

* 'movies.csv'
* 'ratings.csv'

## How It Works

1. Load movie and rating datasets
2. Merge datasets using movieId
3. Create a pivot table (movie vs user ratings)
4. Replace missing values with 0
5. Apply **cosine similarity** to find similar movies
6. Recommend top 5 similar movies

##  How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/your-username/movie-recommendation-system.git
cd movie-recommendation-system
```

### 2. Install dependencies

```bash
pip install pandas numpy scikit-learn
```

### 3. Run the script / notebook

* Open Jupyter Notebook
* Run all cells

OR

```bash
python main.py
```

## Example Usage

Input:
Toy Story (1995)

Output:
Toy Story 2 (1999)
A Bug's Life (1998)
Aladdin (1992)

## 🎯 Learning Outcome

* Understanding of recommendation systems
* Hands-on experience with Pandas and data processing
* Basic knowledge of similarity-based ML models
