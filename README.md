# DSC563 - Visualization Work for Module 6

**Overview**:
- Author: Jeffrey Sirard (MBA student, class of 2027)
- Purpose: For Data Visualization (DSC-563)
- Instructor: Professor Michael McCarthy
- Structure: This README.md serves as a guide to this GitHub repository. The contents include evidence of coursework and context for the final Module 6 presentation in VoiceThread.
- Questions: Email jasirard@utica.edu.

**Background**:
- The purpose of this data visualization is to demonstrate skills learned in DSC-563 Module 6; The audience and questions are hypothetical.
- Learning Objective: Geographic analysis and interpretation.
- Intended audience: CDC’s High Obesity Program (HOP) leadership team.
- Question: Which counties should receive obesity-intervention funding?

**Relevant Links**:
- Colab: https://colab.research.google.com/drive/1ZHFOdsW5-NyyxdEbR-8b4Yxy9J-RhYwk
- GitHub Repository: https://github.com/jasirard/DSC563_M06
- GitHub Profile: https://github.com/jasirard
- Tableau Evidence URL: https://public.tableau.com/shared/CBF2DM2S8?:display_count=n&:origin=viz_share_link
- Tableau Profile: https://public.tableau.com/app/profile/jeffrey.sirard/vizzes

**Assessment Guidance**:

   - All project files are located in this repository; Click to open each file.
   - Evidence (screenshots, before/after charts, etc.) are contained within the Tableau packaged workbook and PowerPoint presentation (see File Directory).

**File Directory**:
- **JSirard-M6-Practice.ipynb**: Google Colab workbook for Module 6 assignment practice using a simulated dataset.
- **JSirard-M6-Practice.twb**: Tableau practice workbook for Module 6 using a simulated dataset.
- **PLACES_Local_Data_for_Better_Health,_County_Data,_2025_release_20261105.zip**: Compressed CDC "PLACES" dataset used for Module 6 analysis and Tableau visualization work; Same dataset used for previous module.
- **JSirard-M6-Tableau.twbx**: Tableau packaged workbook used for CDC dataset analysis and final presentation.
- **DSC 563 Module 6 Presentation.pptx**: PowerPoint presentation used for DSC 563 Module 6 VoiceThread.
- **m6-map-crosstab.png**: Evidence; Tableau Crosstab used for data validation.
- **m6-map-final.png**: Evidence; Final map combines prevalence and population impact into a single view.
- **m6-barchart.png**: Evidence; Bar chart showing the top 15 Southeastern US counties impacted by adult obesity.
- **m6-map-and-barchart.png**: Evidence; Adult obesity burden and paired bar chart.
- **m6-map-initial.png**: Evidence; Base view (from Module 5 improvement).
- **m6-map-burden.png**: Evidence; Adult obesity population impact map by county.
- **m6-map-combined.png**: Evidence; Side-by-side prevalence and population impact maps.
- **m6-map-after.png**: Evidence; Improved Module 6 map.
- **m6-map-before.png**: Evidence; Initial Module 6 map.
- **m6-map-before-and-after.png**: Evidence; Side-by-side map showing improvements.
- **m6-tooltip-perry-county-AL.png**: Evidence; Tooltip used in data validation.
- **m6-tooltip-LA-county-CA.png**: Evidence; Tooltip used in data validation.
- **README.md**: This document!

**Dataset Summary** (CDC PLACES 2023):

_i. Basic Information_:
- Title: CDC PLACES 2023 County Data
- Columns: 22 
- Rows: 229,298 
- Units: Percentage (%)
  
_ii. Assessment/Handling of Null Values_: 
- LocationName is NULL on the national "US" summary row (LocationID = "59"). 
- Data_Value_Footnote_Symbol and Data_Value_Footnote are NULL on standard county rows and populated only where estimates are suppressed or based on partial state reporting 
- All calculated fields exclude missing values using NOT ISNULL([Data_Value]) and NOT ISNULL([LocationID]).
  
_iii. Data Preparation, Calculations, and Filters_:
- Excluded National Summary Row ([StateAbbr] != "US"): Prevents the U.S. total row from double-counting population or skewing county/state averages. 
- Isolated Prevalence Type ([DataValueTypeID] = "CrdPrv"): Separates crude prevalence from age-adjusted prevalence (AgeAdjPrv) so the two are never averaged together. 
- Deduplicated Population Denominator: Weighted rates multiply [Data_Value] * [TotalPop18plus] strictly within a single MeasureId and DataValueTypeID so TotalPop18plus is counted once per county rather than ~70+ times (i.e., dataset is long-form structure) 
- Population Classification: Categorized counties by TotalPopulation into Rural (<50k), Suburban (50k–250k), and Urban (>250k)
- Derived Measure: Calculated Estimated Obese Adults for population impact scatterplot using: Adult Population × (Obesity Prevalence ÷ 100).
- Null values treated as missing; Data for Pennsylvania and Kentucky are not available in the CDC PLACES 2023 dataset.
  
_iv. Data Source and Reuse Information_:
   - Data source: Centers for Disease Control and Prevention (CDC). (2026). PLACES: Local Data for Better Health, County Data 2023 release [Dataset]. U.S. Department of Health and Human Services.
   - URL: https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-County-Data-20/h3ej-a9ec/about_data
   - Status: Last updated September 2026.
   - Reuse: Free public-domain access; Required attribution (credit CDC as the free source); No endorsement or alteration.
   - Note: Due to this dataset being model-based adult estimates, the CDC recommends against using this data to evaluate policies or programs and suggests avoiding time-series comparisons or rankings. In the case of this repository, the dataset is being used for educational purposes only.
