DAX Studio is primary tool for investigating DAX query behavior.

Open PBIX file from local machine Power BI desktop, enable Performance Analyzer, and get the DAX query by clicking Copy query.

   ![image](https://github.com/user-attachments/assets/584e9f7b-6616-4a8f-b3f1-52d537af3280)

DAX Studio

* Connect to your model and run the DAX query.
* Use the Server Timings and Query Plan tabs to inspect:
* FE vs SE operations: Check how many SE queries are triggered.
* Query breakdown: Look for multiple storage engine requests due to filters, joins, or context transitions.
* VertiPaq SE Queries: See if the queries are split due to different segments or columns being accessed.

   ![image](https://github.com/user-attachments/assets/580bbaf7-ca9d-4b1a-96c8-17ec3591e7dc)`


   ![image](https://github.com/user-attachments/assets/f861963d-e768-4b20-9d94-23a76e4d03d2)`

Analyze the Query Plan

In DAX Studio, enable "Show Query Plan" to view:
* Logical Plan: Shows how the FE interprets the query.
* Physical Plan: Reveals how the SE executes it.

Look for:
* Multiple SE calls due to auto-exist, filter propagation, or non-optimal joins.
* Materialization steps that might force intermediate queries.

  ![image](https://github.com/user-attachments/assets/e1634b48-9929-432b-b228-9f21a3fa6ff1)


Tools might be useful for performance diagnose:

![image](https://github.com/user-attachments/assets/5466665a-82a5-44fc-96ed-2eba3e2c0364)

