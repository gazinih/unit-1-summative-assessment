 # 2025-26 Premier League Season Analysis

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Objectives](#objectives)
- [Data Cleaning](#data-cleaning)
- [Data Analysis and Visualisation](#data-analysis-and-visualisation)
- [Key Insights](#key-insights)
- [Technologies Used](#technologies-used)
- [AI Usage](#ai-usage)
- [Credits](#credits)
- [How to Run the Project](#how-to-run-the-project)



## Project Overview

This project dives into the statistical world of football, and more accurately the 2025/26 Premier League season. Modern day sports have been revolutionised throughout the 21st Century with a growing focus on underlying statistical data, which inspired me to experience a surface level entry with this report on sports data analysis into the most watched league in the world.

The project uses Python for data preparation, exploratory analysis and visualisation.

## Dataset

The dataset obtain for the project was sourced from football-data.co.uk
https://www.football-data.co.uk/englandm.php

The dataset contains a wide variety of data from all 380 games from the 2025/26 Premier League season.

The data is predominently used for gambling, and many of its 132 columns were valueless to the objective of this project.

Following ETL and Cleaning, the data contained 30 columns and 380 row, with each row representing a premier league game from that season.

Examples of retains data are goals, shots, shots on target, corners, cards etc.

## Project Objectives

- Analyse the advantages of playing at home
- Investigate scoring patterns.
- Understand how effective teams retained half time leads.
- Compare goalscoring output with shot conversion.
- Investigate the correlation between discipline and results.

## ETL and Data Cleaning

- Loaded in original CVS
- Inspected and sorted missing, duplicate or undefined data.
- Identified large portion of irrelevant data for analysis.
- Removed unneccessary columns.
- Renamed columns to remove abbreviations.
- Converted date to datetime format.
- Devised new statistical data - total goals
                               - goal difference
                               - 1st/2nd half goals
                               - shot accuracy
                               - shot conversion rate

- checked clean data for missing values.
- exported clean data for use in analysis notebook.

The cleaned data was seperated into a new notebook to allow for clarity when differentiating and used as the source for the analysis.

## Data Analysis and Visualisation

The analysis notebook highlighted the folowing:

- Premier League season overview and final standings. 
- Positonal changes throughout the season.
- Results distribution.
- Home fixture advantage.
- Goalscoring frequency per halves.
- Half-time lead retention.
- Goalscoring and conversion correlation.
- Red card affdct on full-time results.

These topics were illustrated through a multitude of various charts and graphs, each chosen to suit the unique topic.


## Key Findings

HOME ADVANTAGE: Home team won 42.6% of games, Away team 30.0%.

SCORING BY HALF: Both teams scored more goals in second half compared to first.

CHANCE EFFICIENCY: Quadrant analysis identified similar results to league table, with insights into teams were stronger attacking or defending.

RED CARDS: results generally appeared worse when teams received a red card, but the sample sizes were small and the timing of dismissals wasn't available, limiting how strongly you can interpret this relationship.

SEASON PROGRESSION: As season progressed, teams position in table became more stagnant and accurate to their quality.


## Technologies Used

- Python - data preparation, analysis and visualisation.
- Pandas - data manipulation and analysis.
- NumPy - numerical operations.
- Matplotlib - data visualisation.
- Jupyter Notebook - ETL an cleaning, analysis and visualisation.
- VS Code - development environment.
- Git and GitHub - version control and project hosting.

## Testing and Validation

- Examined raw datasets columns, rows and data types.
- Checked for missing an duplicate rows/data.
- Checked cleaned data after conversion.
- Verified correct number of rows and columns.
- Checked newly engineered variables for undefined values.
- Restarted and ran all notebook to ensure cells execute as programmed to and successfully.

## AI Usage and Credits

ChatGPT was used to assist with the development and debugging of code.
Code from CodeInstitute LMS was also used to assist in development.

DATA SOURCES:

https://www.football-data.co.uk/englandm.php
https://www.football-data.co.uk/notes.txt

## Limitations and Future Improvements

- Red Card statistic had poor sample size and was not accurate to how long teams spent with red card.
- Timing of goals would have helped with accuracy on holding leads and further the hypothesis of tired players if more goals scored in the last 15 minutes or 90+.
- Identified patterns and relationships between home advantage but did not prove the hypothesis true.
- Illustrating the shots taken to goals scored relationship rather than calculating the stat may have been more insightful.

## How to Run the Project

- Copy this repository.
- Open folder in VS Code.
- Create and activate virtual environment.
- Install required dependencies.
- Open jupyter_notebooks folder
- Run ETL notebook first to prepare and export clean data.
- Run analysis and visualisation notebook using clean data.
- Run all notebook cells to produce analysis and visualisations.