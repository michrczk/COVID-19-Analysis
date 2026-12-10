\# Structure of the dataset



!\[dataset](screenshots/01.png)

Screenshot of the dataset





\## Data transformation 



After downloading the data in CSV format, it was imported into Power BI. The first step in the data preparation process involved adjusting the date and decimal number formats to match the local regional settings.



Next, null values were removed, and fields that could cause data duplication were filtered out. These included: “By Total” and “By Year” in the \*\*Group\*\* column; “United States” and “New York City” (a duplicate of “New York”) in the \*\*State\*\* column; and “All Sexes” in the \*\*Sex\*\* column. The data types were then modified accordingly.



At this stage, overlapping time periods in the \*\*Age Group\*\* column were also filtered out. A duplicate of the \*\*Age Group\*\* column, named \*\*Age Group Sorted\*\*, was then created. Numeric sort values were assigned to the corresponding age group labels, allowing the \*\*Age Group\*\* column to be sorted in ascending order based on \*\*Age Group Sorted\*\*.



!\[dataset](screenshots/02.png)

!\[dataset](screenshots/03.png)

!\[dataset](screenshots/04.png)





\## Conditional column



To sort the text values in the \*\*Age Group\*\* column, a conditional column named \*\*Age Group Selected\*\* was created. The \*\*Age Group\*\* column was then sorted based on the values in the newly created column.



!\[dataset](screenshots/05.png)





\## Measures



To conduct a proper analysis of the available data, the following measures were created:



\*\*Total Covid Share (%)\*\* – used to answer the research question: “How did COVID-19 affect the total number of deaths?”



!\[dataset](screenshots/06.png)



\*\*% COVID with Pneumonia\*\* – used to answer the research question: “What was the relationship between COVID-19 and pneumonia?”



!\[dataset](screenshots/07.png)



