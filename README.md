# ![CI logo](https://codeinstitute.s3.amazonaws.com/fullstack/ci_logo_small.png)
## Dataset Content

The original dataset used in this project was sourced from Kaggle and is known as the **Student Performance Dataset**.  
This is a pre-cleaned dataset used for educational data analysis.

The dataset contains the following variables:

- Hours Studied  
- Previous Scores  
- Extracurricular Activities  
- Sleep Hours  
- Sample Question Papers Practiced  
- Performance Index  

---

## Project Objectives

The aim of this project is to:

- Implement a basic ETL (Extract, Transform, Load) pipeline  
- Identify behaviours linked to higher student performance  
- Support students through evidence-based insights  
- Use data to inform academic support strategies  
- Apply Python data analysis libraries in a structured workflow  

---

## Hypothesis and How to Validate

The general hypothesis is that student performance is influenced by study habits and lifestyle factors.

The key hypotheses are:

- Students who study more hours tend to have a higher Performance Index  
- Students who get adequate sleep (7–9 hours) have a higher Performance Index than those who do not  
- Students who take part in extracurricular activities perform differently compared to those who do not  

These hypotheses are validated using:

- Descriptive statistics  
- Correlation analysis  
- Data visualisations such as bar charts, line plots, histograms, and boxplots  

---

## Project Plan

- The dataset was extracted from a CSV file into a Pandas DataFrame  
- Data inspection was carried out to check for missing values and duplicates  
- Duplicate records were identified and removed  
- Feature engineering was applied to classify adequate sleep (7–9 hours)  
- The cleaned dataset was then used for exploratory analysis and visualisation  
- Visual outputs were used to draw conclusions against the hypotheses  

---

## The Rationale to Map the Business Requirements to the Data Visualisations

- Visualisations were designed to explore relationships between study behaviours and performance  
- Key features such as Hours Studied, Sleep Hours, and Previous Scores were prioritised  
- Less influential variables were analysed with lower emphasis  
- Charts were used to support evidence-based conclusions  

---

## Analysis Techniques Used

- ETL pipeline for data extraction, cleaning, and transformation  
- Exploratory data analysis to summarise key characteristics of the dataset  
- Descriptive analysis to identify trends and averages  
- Correlation analysis to measure relationships between variables  
- Data visualisation to communicate insights clearly  
- Generative AI tools were used selectively to assist with debugging and code optimisation  

---

## Unfixed Bugs

- Some visualisations do not display correctly on GitHub  

---

## Development Roadmap

Challenges faced during development:

- Working with a large dataset  
- Identifying which variables produced meaningful insights  
- Managing documentation alongside deadlines  

Future improvements include:

- Improving handling of larger datasets  
- Enhancing data transformation techniques  
- Expanding feature engineering and statistical analysis  

---

## Main Data Analysis Libraries

- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Plotly  
