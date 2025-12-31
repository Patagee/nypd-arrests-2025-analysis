Data Dictionary
📊 Dataset Overview

Source: NYC Open Data - NYPD Arrest Data (Year to Date)
Time Period: January 1, 2025 - September 30, 2025
Total Records: 212487
File Format: XLSX (Excel Workbook)


📁 Folder Contents
/raw/
Contains the original, unmodified dataset as downloaded from NYC Open Data portal.
File: nypd_arrests_2025_raw.xlsx

Original data with all columns
No transformations applied
Use this for data lineage and verification

/cleaned/
Contains the processed dataset after Power Query transformations.
File: nypd_arrests_2025_cleaned.xlsx

Standardized column names
Data type corrections applied
Duplicate records removed (if any)
Ready for analysis


📋 Key Data Fields
Based on typical NYPD arrest data, your dataset likely includes:
Field NameData TypeDescriptionExample ValuesArrest DateDateDate when arrest occurred01/15/2025Offense DescriptionTextType of offense/crimeAssault, Larceny, Drug PossessionBoroughTextNYC BoroughBrooklyn, Manhattan, Queens, Bronx, Staten IslandAge GroupTextAge range of arrestee<18, 18-24, 25-44, 45-64, 65+GenderTextGender of arresteeMale, FemaleRaceTextRacial categoryBlack, White Hispanic, White, Asian, etc.Arrest MonthText/NumberMonth extracted from arrest dateJanuary, February, etc.

🔧 Data Cleaning Steps Applied
The following transformations were performed using Power Query:

Date Standardization

Converted arrest date to proper date format
Extracted month for temporal analysis


Text Standardization

Converted borough names to title case
Standardized race/ethnicity categories
Removed leading/trailing spaces


Data Type Corrections

Set appropriate data types for each column
Ensured numerical fields are formatted correctly


Data Quality Checks

Checked for and removed duplicate records
Identified missing values
Validated borough names against NYC's five boroughs




📊 Data Dimensions for Analysis
Primary Analysis Dimensions:

Gender: Male, Female
Race: Black, White Hispanic, White, Asian, Other
Age Group: <18, 18-24, 25-44, 45-64, 65+
Borough: Brooklyn, Manhattan, Queens, Bronx, Staten Island
Month: January through September 2025
Offense Type: Various crime categories (filterable via dashboard slicer)


⚠️ Data Limitations & Considerations

Incomplete Year: Data only covers January - September 2025 (9 months)
Arrests vs. Convictions: Data represents arrests only, not criminal convictions
Reporting Accuracy: Based on police records and data entry practices
Demographic Categories: Reflect NYPD's classification system
Missing Data: Some records may have incomplete fields


📖 How to Use This Project

📥 [Download Complete Excel File (40MB) from Google Drive ]- (https://docs.google.com/spreadsheets/d/1gNtaeHLHugzgvLvYkQ43ATNPxO2-Ykvc/edit?usp=sharing&ouid=101465944967919788823&rtpof=true&sd=true)

This workbook includes:
- ✅ Complete cleaned dataset (Jan-Sept 2025)
- ✅ All pivot tables with source data
- ✅ Interactive dashboard with offense-type slicer
- ✅ All 5 pivot charts (gender, race, age, borough, month)

To use the workbook:
1. Click the link above to open in Google Drive
2. Click the Download button (⬇️ icon) at the top
3. Open the file in Microsoft Excel 2016 or later
4. Navigate to Sheet 3 (Dashboard)
5. Use the offense toggle/slicer to filter data dynamically

Quick Navigation
- Sheet 1: Cleaned data (Power Query processed)
- Sheet 2: Pivot tables (visualizations)
- Sheet 3: Interactive dashboard


🔗 Data Source Citation
Official Source: NYC Open Data Portal
Dataset Name: NYPD Arrest Data (Year to Date)
URL: https://data.cityofnewyork.us/
Access Date: November 17,2025

The full Excel workbook (40MB) is hosted on Google Drive due to GitHub's file size limits. All analysis results are available as exported charts and screenshots in this repository. Download the complete workbook using the link in the "How to Use This Project" section above.

📞 Questions About the Data?
If you have questions about:

Data content or fields: Refer to NYC Open Data documentation
Cleaning methodology: Review Power Query steps in the Excel workbook
Analysis approach: See main README.md in project root

