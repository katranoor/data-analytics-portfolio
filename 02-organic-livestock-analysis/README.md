# US Certified Organic Livestock Analysis

## Project Overview

This project explores US certified organic livestock data for 2008 and 2011 using Google Sheets.

The objective is to organise the dataset, apply logical functions, classify livestock production, and compare information across states and climate zones.

## Tools Used

- Google Sheets
- Spreadsheet formulas and functions
- Gemini AI (for learning and understanding formulas)

## What I Practised

### 1. Climate Zone Classification
- Used `SWITCH` to assign climate zones based on each state's region.

### 2. Livestock Tier Classification
- Used `IFS` to classify livestock totals into Tier 1, Tier 2, Tier 3, or None for 2008 and 2011.

### 3. Mastersheet Creation
- Created a Mastersheet using cross-sheet references.
- Used `IF` to identify changes in livestock tiers between 2008 and 2011.
- Applied conditional formatting to highlight increases, decreases, and unchanged tiers.

### 4. Mid-Sized Dairy Farm Analysis
- Used `COUNTIFS` to count states with between 1,000 and 10,000 milk cows.
- Used `SUMIFS` to calculate milk cow totals by climate zone.
- Calculated each climate zone's percentage contribution to the national total.

## Key Learning

This exercise helped me practise combining logical functions and conditional formulas to organise data and compare results across different years.

## Project Status

**Completed:** Steps 1 and 2.

**In progress:** Remaining lookup functions and data transformation exercises.

## Project File

[Open the analysis in Google Sheets](https://docs.google.com/spreadsheets/d/1ZVZAsNyoyCDYo9pmy8TD-yOaGDAGGBok/edit?usp=sharing&ouid=106094294360564571392&rtpof=true&sd=true)
