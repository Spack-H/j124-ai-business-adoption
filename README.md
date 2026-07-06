# The AI Hype Gap in U.S. Businesses

**AI is spreading through U.S. businesses, but not evenly — and not mostly through reported total employment cuts.**

Artificial intelligence is often discussed as if it has already transformed every workplace. But the U.S. Census Bureau’s Business Trends and Outlook Survey tells a more careful story. In the 2026 AI Supplement, fewer than one in five U.S. employer businesses reported using AI in any business function during the previous two weeks. Adoption was much higher in information, professional services, education, finance, and larger firms than in many other parts of the economy. And among businesses that did use AI, the survey suggests AI was more often used to supplement employee tasks than to perform tasks previously done by employees.

This project navigates: **How widespread is AI adoption among U.S. employer businesses, which kinds of businesses are using it most, and what does the data suggest about whether AI is assisting workers or replacing work?**

## Summary of findings

The data does not support a simple story that “everyone is using AI” or that AI is already causing widespread reported total employment cuts across businesses. Instead, the strongest finding is uneven adoption. Nationally, **17.9%** of U.S. employer businesses reported using AI in any business function in the last two weeks, while **21.6%** expected to use AI in the next six months. AI use was especially high in information, professional/scientific/technical services, educational services, and finance and insurance.

The job-related findings are also more complicated than the hype. Among businesses that reported using AI, **43.7%** said AI was used to supplement or enhance a task performed by an employee, compared with **10.1%** that said AI was used to perform a task previously done by an employee. A separate employment-effect question found that **95.7%** of AI-using businesses reported no change in total employment from AI use in the last six months.

The best-supported takeaway is not that AI has no labor effect. The safer conclusion is that this survey does **not** support a simple narrative of universal AI adoption or widespread AI-driven employment cuts.

## Data source

This project uses one main dataset:

**U.S. Census Bureau, Business Trends and Outlook Survey (BTOS), Artificial Intelligence Supplement Table 2026**

Source links:

- Census BTOS data downloads page: https://www.census.gov/hfp/btos/data_downloads
- Direct workbook download: https://www.census.gov/hfp/btos/downloads/AI_Supplement_Table_2026.xlsx
- BTOS program overview: https://www.census.gov/data/experimental-data-products/business-trends-and-outlook-survey.html

The workbook includes national, sector, and employment-size response estimates. I used these sheets for the final analysis:

- `National Response Estimates`
- `Sector Response Estimates`
- `Employment Response Estimates`
- `Data Dictionary`

Google Sheets working file: **https://docs.google.com/spreadsheets/d/1xRCbB0-ioWlqHNxelTSBUc3fj_WtVTrMzbB2KH1xNCI/edit?usp=sharing**

## Methods

I downloaded the Census BTOS AI Supplement workbook and worked with it in Google Sheets. I kept the original workbook tabs unchanged and created separate clean tabs for the analysis and chart-ready tables.

For the national AI-use callout, I used the `National Response Estimates` sheet and filtered to `Question ID = 1` and `Answer = Yes`. I also used `Question ID = 11` and `Answer = Yes` to include expected AI use in the next six months.

For the industry chart, I used the `Sector Response Estimates` sheet, filtered to `Question ID = 1` and `Answer = Yes`, and used the `Estimate` column. I added readable sector labels using a sector-code map. I excluded non-data/footer rows from the chart. I also excluded `XX` from the main industry chart because it is a multi-sector category, not a single industry sector.

For the task-use chart, I used the `National Response Estimates` sheet and filtered to `Question ID = 3`. I kept all four answer categories, shortened the labels for readability, and converted the estimates into numeric percentages.

For the employment-effect companion chart, I used the `National Response Estimates` sheet and filtered to `Question ID = 6`. I kept all three answer categories: increased total employment, decreased total employment, and no change.

For the firm-size chart, I used the `Employment Response Estimates` sheet and filtered to `Question ID = 1`. I kept all answer categories in the cleaned firm-size tab, then used the `Answer = Yes` rows for the chart because AI adoption is measured as the share of businesses reporting current AI use. I added readable firm-size labels from the workbook’s `Data Dictionary` and ordered the chart from smallest to largest employment-size class.

For charting, I converted percentage values from text into usable numeric values, then formatted them as percentages in the final charts.

![Big number callout showing that 17.9% of U.S. employer businesses reported current AI use and 21.6% expected to use AI in the next six months](Charts/Figure1.png)

**Figure 1. National AI use and expected adoption.** About **17.9%** of U.S. employer businesses reported using AI in any business function in the last two weeks. A slightly higher share, **21.6%**, expected to use AI in the next six months.

**Method note:** Current AI use comes from the `National Response Estimates` sheet, filtered to `Question ID = 1` and `Answer = Yes`. Expected AI use comes from the same sheet, filtered to `Question ID = 11` and `Answer = Yes`.

**Source:** U.S. Census Bureau, Business Trends and Outlook Survey, AI Supplement Table 2026.

![Horizontal bar chart showing how AI-using businesses reported using AI for employee-related tasks](Charts/Figure2.png)

**Figure 2. AI is reported more often as task assistance than task replacement.** Among businesses that reported using AI, **43.7%** said AI was used to supplement or enhance a task performed by an employee, compared with **10.1%** that said AI was used to perform a task previously done by an employee. The chart also includes businesses that reported AI introduced a new task and businesses that selected none of the listed task uses.

**Method note:** I used the `National Response Estimates` sheet and filtered to `Question ID = 3`. I kept all four answer categories, converted the estimates into numeric percentages, and shortened the labels for readability. These responses should not be added together as parts of a 100% total.

**Source:** U.S. Census Bureau, Business Trends and Outlook Survey, AI Supplement Table 2026.

![Horizontal bar chart showing reported employment effects among AI-using businesses](Charts/Figure3.png)

**Figure 3. Most AI-using businesses reported no total employment change.** Among businesses that reported using AI, **95.7%** reported no change in total employment from AI use in the last six months. Much smaller shares reported increased total employment (**2.3%**) or decreased total employment (**2.0%**).

**Method note:** I used the `National Response Estimates` sheet and filtered to `Question ID = 6`, which asks AI-using businesses how AI affected total employment in the last six months. I kept all three answer categories and converted the estimates into numeric percentages for charting.

**Source:** U.S. Census Bureau, Business Trends and Outlook Survey, AI Supplement Table 2026.

![Horizontal bar chart showing AI adoption by sector](Charts/Figure4.png)

**Figure 4. AI adoption varies sharply by industry.** AI use was highest in information, professional/scientific/technical services, educational services, and finance and insurance. It was much lower in sectors such as agriculture, transportation, mining, and accommodation and food services.

**Method note:** I used the `Sector Response Estimates` sheet, filtered to `Question ID = 1` and `Answer = Yes`. I kept the sector code and estimate, added readable sector labels, converted estimates into numeric percentages, removed non-sector/footer rows, excluded the `XX` multi-sector category, and sorted the chart from highest to lowest AI adoption.

**Source:** U.S. Census Bureau, Business Trends and Outlook Survey, AI Supplement Table 2026.

![Column chart showing AI adoption by firm size](Charts/Figure5.png)

**Figure 5. Larger businesses report higher AI adoption.** AI use was similar among the smallest employer businesses, but it increased in larger employment-size classes. Businesses with **250 or more employees** reported the highest AI adoption at **30.6%**, compared with **17.6%** among businesses with **1-4 employees**.

**Method note:** I used the `Employment Response Estimates` sheet and filtered to `Question ID = 1`, which asks whether the business used AI in any business function in the last two weeks. I kept all answer categories in the cleaned firm-size tab, then used the `Answer = Yes` rows for the chart because AI adoption is measured as the share of businesses reporting current AI use. I added readable firm-size labels from the workbook's `Data Dictionary`, converted estimates into numeric percentages, and ordered the chart from smallest to largest employment-size class.

**Source:** U.S. Census Bureau, Business Trends and Outlook Survey, AI Supplement Table 2026.

## Limitations and ethics

This project uses survey estimates, not exact counts of every business. The Census publishes standard errors with the BTOS estimates, so the percentages should be read as approximate measures with uncertainty. The dataset is still useful for showing broad patterns, but the numbers should not be treated as perfectly precise.

The survey also covers employer businesses, not every worker or workplace. It does not show individual occupations, wages, layoffs, freelancers, contractors, or non-employer businesses. Because of that, this project cannot show who personally benefits from AI, who may be harmed by it, or how AI changes the daily work of specific employees.

The employment findings need especially careful wording. When most AI-using businesses report “no change” in total employment, that does not mean AI had no effect on workers. A business could keep the same number of employees while changing job tasks, hiring needs, productivity expectations, or required skills. The data also cannot prove that AI caused employment to increase or decrease; it only shows what businesses reported.

There is also an ethical risk in overstating either side of the AI jobs debate. It would be misleading to use this dataset to claim that AI is destroying jobs across the economy. It would also be misleading to claim that AI has no labor consequences. The most responsible conclusion is narrower: in this survey, AI-using businesses more often reported task assistance than task replacement, and most reported no total employment change.

A fuller story would need more reporting beyond the dataset. Interviews with workers, business owners, labor economists, and AI researchers could help explain how AI is changing work in practice. Additional data on occupations, wages, layoffs, and worker demographics would also be needed to understand who is most affected.

## Final takeaway

The BTOS AI Supplement does not support a simple story that AI has either transformed every business or caused widespread reported job replacement. Instead, it points to a more uneven and early-stage adoption pattern. AI use is concentrated in certain sectors and larger firms. Among businesses that use AI, the most common task-related pattern is assistance or enhancement of employee tasks, not direct replacement of tasks previously done by employees. That does not mean AI has no labor-market consequences, but it does mean the best-supported story is more careful than the hype.

## Files in this repository

- `README.md`: Final data story.
- `BTOS AI Adoption Analysis - J124 Final Project.xlsx`: Working analysis workbook with raw tabs, cleaned tabs, and chart figures.
- `data/AI_Supplement_Table_2026.xlsx`: Original Census BTOS AI Supplement workbook.
- `Charts/Figure1.png`: National AI use callout.
- `Charts/Figure2.png`: AI task assistance vs replacement chart.
- `Charts/Figure3.png`: Employment-change chart.
- `Charts/Figure4.png`: AI adoption by sector chart.
- `Charts/Figure5.png`: AI adoption by firm size chart.
