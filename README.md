# Mini-Project---Indian-Crimes-Data
It includes Data cleaning in excel power query using - changing Data type, rectifying errors, limiting rows, creating custom column and loading it to excel.

Indian Crime Data - Read Me File

1.	Opened Crime Dataset India in Power Query through Excel.
2.	Kept first 9000 Rows to Take the Crime Data of the year 2020
3.	Changed data type of Column
  •	Report Number, Crime Code, Victim Age, Police Deployed – Whole Number
  •	Date Reported, Date of Occurrence – Date
  •	Time of Occurrence – Time
  •	City, Crime Description, Weapon Used, Crime Domain, Case Closed, Date Case Closed - Text
4.	Date Case Closed Column contains text as well as date so it is given as Text. 
5.	Deleting Column Crime Code – Because it doesn’t contain anything for my visualization.
6.	Added three Columns using if, else functions –
  •	Days taken Case to Close from Occurrence
  •	Days taken Case to Close from Reported
  •	Days Taken to Report Case from the Occurrence
