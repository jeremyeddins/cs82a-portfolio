# CS 82A Final Project: FEMA Disaster Declaration Trends

**Author:** Jeremy Eddins  
**Course:** CS 82A – Introduction to Data Science  
**Institution:** Santa Monica College

## Research Question

How have the frequency, types, and geographic distribution of federally declared disasters in the United States changed from 2005 through 2025, and what might these trends reveal about disaster response needs?

## Project Overview

This project analyzes FEMA disaster declarations between 2005 and 2025 using Python and Google Colab.

The goal is to understand how federal disaster declaration patterns have changed over time, which disaster types appear most frequently, and which states have received the most declarations.

The analysis also examines how different declaration categories influence the results.

## Data Source

**Dataset:** FEMA Disaster Declarations Summaries (Version 2)

**Source:** Federal Emergency Management Agency (FEMA), OpenFEMA

**Dataset:** https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2

**Usage Terms:** https://www.fema.gov/about/openfema/terms-conditions

**Study Period:** 2005–2025

The original dataset contained 70,702 records and 29 columns.

## Data Cleaning Log

### Missing Values

I checked all columns for missing values. Five columns contained missing information, but none of the primary fields required for my analysis were missing values.

I left unrelated missing values unchanged because they did not affect the research question.

### Date Formatting

I converted the declarationDate column to datetime format to analyze declarations by calendar year.

All dates converted successfully.

### Study Period

I filtered the dataset to include declarations from 2005 through 2025.

This reduced the dataset from 70,702 records to 42,169 records.

### Duplicate Declaration Records

Some disaster declarations appeared multiple times because different counties or geographic areas were included.

I used femaDeclarationString to identify unique declarations and avoid counting the same declaration multiple times.

This resulted in 2,817 unique declarations.

### Declaration Categories

I analyzed all federal declaration types together and then separately examined Major Disaster (DR) declarations.

This helped identify differences between overall declaration activity and major disaster declarations.

## Findings

### Finding 1: Annual Declaration Trends

![Annual FEMA Disaster Declarations (2005–2025)](Final%20Project%20-%20Annual%20FEMA%20Disaster%20Declarations%20%282005-2025%29.png)

Federal disaster declarations fluctuated considerably between 2005 and 2025.

The two largest spikes occurred in:

- 2011: 242 declarations
- 2020: 315 declarations

I investigated whether large spikes were becoming more frequent. Using more than 150 declarations as a threshold, four years qualified: 2005, 2011, 2020, and 2024.

The gaps between those years were 6, 9, and 4 years, so there was no consistent pattern of increasingly frequent spikes.

### Finding 2: What Drove the Spikes?

Different disaster types contributed to the two largest spikes.

- In 2011, fire accounted for 116 declarations.
- In 2020, biological incidents accounted for 165 declarations.

This demonstrates how different types of emergencies can influence annual declaration counts.

### Finding 3: Most Common Disaster Types

![Top 10 FEMA Declaration Types](Final%20Project%20-%20Top%2010%20FEMA%20declaration%20Types.png)

The most common FEMA declaration categories were:

1. Fire: 1,116
2. Severe Storm: 719
3. Hurricane: 290
4. Flood: 246
5. Biological: 167

However, 1,059 of the 1,116 fire declarations were Fire Management Assistance declarations.

This distinction is important because Fire Management Assistance declarations follow a different process than major disaster declarations.

### Finding 4: Geographic Distribution

#### Chart 3: All FEMA Disaster Declarations

![Top 15 States by All FEMA Declarations](Final%20Project%20-%20Top%2015%20States%20by%20FEMA%20Disaster%20declarations.png)

#### Chart 4: Major Disaster Declarations Only

![Top 15 States by Major Disaster Declarations](Final%20Project%20-%20Top%2015%20States%20by%20Major%20Disaster%20Declarations.png)
California had the most declarations overall:

- California: 266
- Texas: 185
- Oklahoma: 185

Fire accounted for most declarations in all three states.

When I limited the analysis to Major Disaster (DR) declarations, the rankings changed:

- Oklahoma: 54
- California: 49
- Kansas: 42
- Missouri: 41

Texas was no longer among the top 15 states.

This demonstrates how the type of declaration being analyzed can significantly influence geographic comparisons.

## Limitations

- Federal declarations do not represent every disaster that occurred.
- Declaration counts may be influenced by federal policies and administrative decisions.
- Different declaration types serve different purposes.
- Declaration counts do not measure disaster severity, economic losses, or populations affected.
- The dataset is updated regularly, so future downloads may produce different results.
- State comparisons do not account for differences in population, geographic size, or disaster exposure.

These limitations mean the results should not be interpreted as direct evidence that disaster risks are increasing.

## How to Run the Analysis

1. Open `final_project_fema.ipynb` in Google Colab.
2. Run the notebook from top to bottom.
3. The notebook downloads the FEMA dataset directly from the official OpenFEMA CSV endpoint.
4. Review the cleaning steps, statistical results, charts, and interpretations.

**Tools:** Python, pandas, matplotlib, and Google Colab.

## Ethics and AI Use

This project uses publicly available FEMA disaster declaration data and does not require personally identifiable information.

I used Microsoft Copilot to assist with Python syntax and troubleshooting.
