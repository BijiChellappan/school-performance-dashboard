# School Performance Dashboard (Power BI)

One view of attainment, progress, attendance and gender gaps for a K–12 school. The dashboard is built for school leaders and covers the measures that school inspectors (KHDA, ADEK, MoEHE) look at most.

![Overview page](images/01_overview.jpg)

## The business question
Where is the school below target, and where should leaders focus support?

## Dataset
This is a simulated dataset for a fictional Gulf K–12 school, school year 2025–26. **It is not real student data.**
- 791 students (Grades 1–12, girls and boys)
- 11,865 term assessment results in Arabic, English, ICT, Mathematics and Science
- GL Progress Test results in English, Mathematics and Science
- Weekly attendance records: days possible, days present and late arrivals

## How it was built
- **Data model:** a star schema with Students, Subjects and Terms dimension tables, three fact tables (Assessments, GL_ProgressTests, AttendanceWeekly) and seven one-to-many relationships
- **DAX:** 25 measures, including traffic-light colour measures checked against school targets (95% attendance, 70% good or better, 75% expected progress)
- **Interactivity:** Term, Grade and Gender slicers are synced across all pages, and clicking any chart cross-filters the page
- **Design:** a custom theme in navy and light blue, with consistent KPI cards on every page

## Pages
| Page | What it shows |
|---|---|
| Overview | Headline KPIs, attendance by month, attainment bands, scores by subject and grade |
| Attainment | Grade × subject heatmap, good-or-better rate by subject |
| Progress | Progress category by grade, value added by subject (SAS points) |
| Attendance | Attendance by grade against the 95% target, late arrivals by month |
| Gender gaps | Girls vs boys by subject and by grade |
| About the data | Sources, measure definitions, traffic-light thresholds, key findings |

## Key findings
- Only **56.5%** of results are good or better, against a 70% target. English is the weakest subject at **48.7%**.
- **Grade 7 Mathematics** is the lowest result in the school (60.0), about 7 points below the school's Maths average.
- Progress is positive: **78.6%** of results are at expected progress or above. Value added is strongest in Science (+1.6 SAS) and almost flat in English (+0.1).
- Boys trail girls in English by **3.7 points** (62.6 vs 66.3). The other subjects are within 1 point.
- Attendance is **94.6%**, just below the 95% target. Only Grade 4 meets the target, and attendance dips to about 93% in March (Ramadan).

## Recommendations
1. Run Grade 7 Mathematics intervention groups, reviewed every half-term.
2. Start a reading and writing programme aimed at boys.
3. Contact families early when a student's attendance falls below 90%.

## Files
| File | Description |
|---|---|
| `School_Performance_Dashboard.pbix` | Power BI report (open with Power BI Desktop, free) |
| `School_Performance_Dashboard.pdf` | All six pages as a PDF |
| `School_Performance_Data.xlsx` | The simulated dataset |
| `School_Portfolio_Theme.json` | Power BI theme file |
| `images/` | Screenshots of each page |

## Author
**Biji Chellappan**, Business & Data Analytics Professional
[LinkedIn](https://www.linkedin.com/in/biji-chellappan-801b0a24/) · [Portfolio](https://biji-sales-coordinator.netlify.app/)
