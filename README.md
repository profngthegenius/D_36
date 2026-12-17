RENTLENS
BuildingBloCS Datathon 2026 · Singapore HDB rental affordability

Two friends can each spend S$1,300 a month on rent. Where should they look for a whole 3-room HDB flat? In Q3 2026, Woodlands was the only qualifying town whose median rent fit their budget. Raising the limit by S$50 each brought five more towns within reach.

RENTLENS uses 218,650 historical HDB rental approval records and official income statistics to compare rents, explore affordability and help renters decide where to start looking.
Run the dashboard in Google Colab
1. Download [FINAL_RENTLENS_Colab.ipynb](./FINAL_RENTLENS_Colab.ipynb) and [RENTLENS_Data.zip](./RENTLENS_Data.zip) from this repository. Keep the ZIP compressed.
2. Open Google Colab and select File → Upload notebook.
3. Choose FINAL_RENTLENS_Colab.ipynb. This is the version to run.
4. Select Runtime → Run all.
5. When the upload prompt appears in Section 1, choose RENTLENS_Data.zip.
6. Scroll to Section 7 and wait for the Streamlit dashboard to appear below the launch cell.
The dashboard has been launched successfully in Google Colab. If you start a fresh runtime, run the notebook from the beginning and upload the data ZIP again. No local Python installation or Git clone is needed.
Try the budget calculator
Select Q3 2026, 3-room and two equal shares. Change the monthly budget per person to reproduce these results.
Per person	Combined monthly budget	Towns whose median fits
S$1,300	S$2,600	1
S$1,350	S$2,700	6
S$1,400	S$2,800	10


The calculator includes towns with at least 20 approvals for the selected quarter and flat type. It calculates the median using every rent in each group before applying the budget. It also shows how many individual approvals fell within budget.

At S$2,600, 31 of 51 Woodlands approvals fit. In Yishun, 77 of 173 fit even though the town median exceeded the budget. Woodlands had the higher share, while Yishun had more examples. Both figures can help renters plan their search.
Research questions and findings
Question	Result
How much did rents rise?	The median monthly rent for a whole flat rose from S$2,100 in Q3 2021 to S$3,200 in Q3 2026, up 52.4%.
Which towns saw the fastest growth?	Combining all flat types, Clementi and Jurong East tied at 66.7%. Giving 3-, 4- and 5-room growth rates equal weight put Woodlands first at 63.6% among 19 qualifying towns.
Which flat type rose fastest?	Executive flats led at 62.5%, followed by 2-room flats at 56.7%.
What was associated with rent?	In Q3 2026, rent had a positive correlation with block height (+0.37) and a negative correlation with building age (−0.21). These relationships cannot establish why rents rose.
Did young workers’ incomes keep pace?	From 2021 to 2025, median gross monthly income for full-time employed residents aged 15–29 rose 25.0%. Over those same years, the Q3 whole-flat rent median rose 52.4%.


Data sources
All four data snapshots were accessed for project analysis on 17 December 2026.
Dataset and publisher	Use in RENTLENS	Licence or terms
Renting Out of Flats from Jan 2021 · Housing & Development Board (HDB)	Calculate rental trends and budget matches from individual approvals.	Singapore Open Data Licence
Median Rent by Town and Flat Type · HDB	Check calculated medians by quarter, town and flat type.	Singapore Open Data Licence
HDB Property Information · HDB	Match block and street to building age, height and dwelling count.	Singapore Open Data Licence
Median Gross Monthly Income From Employment of Full-Time Employed Residents by Age · Manpower Research and Statistics Department, Ministry of Manpower (MOM)	Compare annual income benchmarks with Q3 rents for the same years.	MOM Terms of Use


Method and limitations
- Time period. The five-year comparison uses July–September in both years. The approvals file ends in November 2026, so the final quarter is incomplete.
- Data quality. Town and flat-type labels were standardised before matching. Repeated rows were retained because separate leases may share all visible fields. The source has no unique lease ID.
- Town rankings. Comparing the same three flat types reduces the effect of changes in the mix of homes rented. Each type needs at least 20 approvals in both comparison quarters.
- Affordability. MOM gross income excludes employer CPF. It is a population benchmark. The calculator uses a separate take-home pay amount entered by the user.
- Housing search. HDB rents are owner-declared. Past approvals do not guarantee current availability. Equal shares estimate the cost of splitting a whole lease. The data does not establish bedroom rents, travel times or the effect of nearby amenities.
Technology
Google Colab runs the Python notebook. pandas and NumPy handle data processing and calculations, Matplotlib draws the charts, and Streamlit provides the interactive dashboard.
