# DATA228: Homework 1

## Overview
This assignment explores distributed databases, conversational data analysis with PandasAI, code generation with Code Llama, and MapReduce pseudo code.

## Dataset
- **Movie Dataset** from Kaggle: https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset
- 45,000+ movies with metadata including budget, revenue, ratings, genres, runtime, and popularity

## Structure

### 1. Distributed Databases
- **1.a** — How ACID properties are enforced across multiple nodes (2PC, WAL, MVCC, Quorum, CAP theorem)
- **1.b** — LinkedIn job market analysis for PySpark and distributed database skills
- **1.c** — ZipRecruiter job market analysis for the same skills

### 2. PandasAI - Conversational Data Analysis
- **2.ii** — Dataset selection (Kaggle Movies Dataset)
- **2.iii** — Research questions about movie financial success and ratings vs revenue
- **2.iv(a)** — PandasAI setup and data loading
- **2.iv(b)** — Conversational queries using Gemini 2.5 Flash API
- **2.iv(c)** — Follow-up deep dive questions (correlations, ROI, trends)
- **2.v** — Reflection and interpretation (5 sub-sections)
- **2.vi** — [Blog post on Medium](https://medium.com/p/469eafb30e04?postPublishedType=initial)

### 3. Code Llama - Code Generation
- **3.a** — Research questions about ML pipeline generation
- **3.b** — Environment setup (Sourcegraph Cody in VS Code)
- **3.c** — Code generation conversation and generated code
- **3.d** — Analysis, refinement, and testing of generated code
- **3.e** — Reflection: prompt experiments, Gradient Boosting comparison, seaborn visualizations, best practices
- **3.f** — [Blog post on Medium](https://medium.com/@aneessaheba.guddi/using-code-llama-to-build-a-movie-rating-prediction-model-2adcc3689a47)

### 4. MapReduce Pseudo Code
- **4.a** — Median of a series of random integers
- **4.b** — Determinant of a 3x3 matrix
- **4.c** — Eigenvalues of a 3x3 matrix

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install pandas pandasai ipykernel scikit-learn google-generativeai
```

Then select the **HW1 venv** kernel in VS Code before running the notebook.

## Files
- `HW1.ipynb` — Main notebook with all answers
- `movies_metadata.csv` — Movie dataset
- `credits.csv`, `keywords.csv`, `links.csv`, `ratings.csv` — Supporting dataset files (not used directly)

