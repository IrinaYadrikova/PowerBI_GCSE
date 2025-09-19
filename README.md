
# GCSE Education & Family Support Dashboard (UK) - Power BI
![Dashboard Page 1](Images/Page1.png)

[View interactive dashboard here on the Power BI Service](https://app.powerbi.com/groups/133d4ca0-c874-4b93-afc1-b582811f20bb/reports/7d087033-27c4-42fa-9dd1-86507aeb92b8?ctid=3f588f45-c14f-4d09-b4a3-6048811e1734&pbi_source=linkShare&bookmarkGuid=6da8b314-ccab-4817-9383-71c0216032dd)

## Project Overview 

This Power BI report provides an insightful and interactive analysis of GCSE outcomes and family support metrics across London boroughs and UK regions. The dashboard is designed to help stakeholders such as education leaders, policymakers, and researchers understand performance trends, demographic breakdowns, and regional comparisons in a clear and engaging way.

- Theh dataset cover acheivements in state-funded schools only.	
- Date.available	2021/22 to 2023/24.	

### Pages Included

1. **London Borough Summary**  
   - Lists all London boroughs and key overall GCSE metrics (e.g. average Attainment 8 score overall and specified for those who speak English as a first language and to those for whom English is a second language ).
   - Users can **filter by year period** and **drill through** for more detailed information to a chosen borough.

![Dashboard Page 1](Images/Page1.png)
2. **Borough Drill Through View**  
   - Offers deeper insights into a selected borough.
   - Includes Attainment 8 scores (overall, English-first, other languages), slicers for gender and year, benefit claims status, and GCSE performance breakdown by gender.

![Dashboard Page 2](Images/Page2.png)
3. **Regional and National View**  
   - Shows GCSE outcomes and benefits distribution across England’s regions.
   - Displays % of pupils achieving Grade 4+ (pass) and Grade 5+ (strong pass).
   - Includes bar charts and slicers to compare different regions and years.

![Dashboard Page 3](Images/Page3.png)
---

## Skills Showcased

### Data Transformation with Power Query
- Cleaned and reshaped raw datasets.
- Ensured consistent year formatting (`2021/22`, `2022/23`, etc.).
- Merged and joined multiple datasets (e.g. GCSE results, family benefits) for integrated analysis.

### DAX Calculations & Measures
- Created dynamic **measures** (e.g. Previous Year Average, YoY % change).
- Used `CALCULATE()`, `FILTER()`, `MAX()`, and `REMOVEFILTERS()`  and etc.

### Core Charts and Cards
- **Gauge Charts** to show performance vs. MAX and MIN scores.
- **Cards** to display key metrics like total pupils, Attainment 8 scores, English vs. non-English speakers.
- **Bar/Column Charts** for benefit claim distributions by age and number of children.

### Geospatial Mapping
- Used **Shape Map** to visualize London boroughs.
- Added **drill-through** to explore borough-level educational outcomes from the map.

### Dashboard Design
- Followed a **modern, clean layout** with unified color themes (ink blue, muted greys, soft highlights).
- Used buttons and visual spacing for intuitive navigation and storytelling.

### Interactive Filtering
- **Slicers** for:
  - Boroughs
  - Gender
  - Year period
  - Region

- **Slicers** dynamically update visuals and provide contextual insight.

### Drill-Through Reports
- Enabled drill-through from borough selection to detailed achievement breakdown.
- Maintains year and gender filters across pages wheneven data is avalible.

### Buttons, Navigation and UX
- Clear back button navigation.
- "Clear All Slicers" functionality.
- Guided layout using bookmarks and consistent page formatting.

---

## Key Takeaways

This Power BI dashboard transforms complex educational and social data into an intuitive and insightful report. Through visual storytelling and interactivity, it enables stakeholders to:

- Monitor GCSE attainment across regions and boroughs.
- Evaluate trends in student performance and socio-economic support.
- Compare metrics by gender, language, and benefit status.
- Drill down into borough-specific issues for policy planning or school improvement.

Overall, the dashboard empowers educators, policymakers, and local authorities with the data they need to drive informed decisions in education and family support.

---
## File Structure
PowerBI_GCSE_Dashboard
─📊 PowerBI_Report.pbix
── 📄 README.md
── 📁 images


---

## Additional Notes

- Dataset sourced from official government education and welfare datasets.
- Designed for **GCSE-level education analysis in the UK** context.
- Responsive layout designed for screen and presentation sharing.

Name of the datasets:
1. GCSE and Equivalent Results by sex 
2. GCSE Results by First Language
3. Child benefit by family size borough							
-  Title	GCSE results by Location of Educational Institution                                   
- 	Description	GCSE and Equivalent results and associated contextual value added measures of 15-year-old pupils in maintained schools.								
						
**Rights of the datasets** 	DFE								

More info	https://www.gov.uk/government/organisations/department-for-education/about/statistics								
Download from	https://www.gov.uk/government/collections/statistics-gcses-key-stage-4								
							
						