# Assesment Submission Applied Statitics
**Author:**Vanessa de Oliveira Lyra 

## Table of Contents
 - [Project Purpose](#project-purpose)
 - [Setup Instructions](#setup-instructions)
 - [Install Dependencies](#install-dependencies)
 - [Implementations](#implementations)
    - [Problem 1](#problem-1)
    - [Problem 2](#problem-2)
    - [Problem 3](#problem-3)
    - [Problem 4](#problem-4)
- [References](#references)

## Project Purpose
This repository contains my submissions for the Applied Statistics module completed as part of the Higher Diploma in Science in Computing in Data Analytics at ATU.
This project is written in Python, in a single file called [problems.ipynb](#problems.ipynb)
The purpose of this assessment is to apply statistical methods to analyse data, create visualisations and explain the results.
The Iris dataset is used for the problems. It contains measurements of 150 flowers from three species: Setosa, Versicolor and Virginica.

## Install Dependencies

All required libraries are listed in requirements.txt  


## Setup Instructions

Clone this GitHub repository:
<pre> git clone https://github.com/vanelyraa/applied-statistics.git</pre>

Navigate the project directory:
<pre> cd https://github.com/vanelyraa/applied-statistics.git </pre>

Create a virtual environment (optional):
<pre> python3 -m venv venv </pre>

Activate virtual environment (optional):  
For windows: <pre> venv\Scripts\activate </pre> 
For MacOS: <pre> source venv/bin/activate  </pre> 

Install required dependencies:
<pre> pip install -r requirements.txt </pre>

Start Jupyter Notebook:
<pre> jupyter notebook problems.ipynb </pre>


## Implementations

#### Problem 1 Exploring Petal Length: 
In this problem I investigate the distribution of petal lengths in the Iris dataset. I created a histogram showing the petal lengths of all 150 flowers, with a normal distribution using the mean and standard deviation calculated from the data.
I also created separate histograms with normal distribution curves for Setosa, Versicolor and Virginica.
The mean and standard deviation were calculated for the dataset and each species.
I've compared the results and discussed if a normal distribution was suitable or not for the dataset and for each species.


#### Problem 2 Correlation Between Petal Length and Petal Width: 
In Problem 2 I investigate the relationship between petal length and petal width in the dataset.I calculated the Pearson correlation coefficient for all 150 samples and for each species.
I created scatter plots to visualise the relationship between the two measurements, with fitted straight lines using NumPy.
The results show a very strong positive correlation for the complete dataset, but the correlation is different within each species.Versicolor has the strongest correlation between the individual species, while Setosa and Virginica have weaker correlations.

#### Problem 3: 
In this problem, I've investigated the differences in petal length and petal width between the three Iris species. I performed independent samples t-tests using scipy.stats.ttest_ind for each pair of species.For each comparison, I stated the null and alternative hypotheses, calculated the t-statistic p-value, and used a significance level of 0.05.The results were presented in a single table and presented significant differences in petal length and petal width between each pair of species.

#### Problem 4: 
In this problem, I've used one-way ANOVA to investigate differences in petal length and petal width between the species.
I used scipy.stats.f_oneway to compare the three species, calculated the F-statistic, p-value, and same significance as exercise 3.
I've also investigated Type I errors, running 10,000 simulations for a single t-test and another 10,000 simulations for three pairwise t-tests. Finally, I compared the results from the t-tests and ANOVA and explained why ANOVA is generally preferable when comparing more groups.


## References

The Applied Statistics lecture notes and code examples provided during the module were used as the main sources for this assessment. Adittional research was performed online and across Python documentations.
References are included throughout problems.ipynb, next to the relevant code and explanations.

** End **

