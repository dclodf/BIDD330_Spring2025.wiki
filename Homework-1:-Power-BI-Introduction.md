 A Practical Guide to Building Power BI Reports: Connecting to Data, Authoring DAX Measures, and Designing Visualizations

Introduction
Power BI has emerged as a leading self‑service business‑intelligence platform, enabling organizations to convert raw data into actionable insights. While easier than other similar interfaces, building reports still requires understanding how data connectivity, the DAX language, and the visualization layer interact. This paper distills those fundamentals into practical steps and best practices.

  1. Connecting Power BI Desktop to a Server

 1.1 Launch and Data Source Selection
1. Open **Power BI Desktop**.
2. On the **Home** ribbon, select **Get data ▸ SQL Server**.

 

 1.2 Configure Connection Details
Server Name: uwc-studentsql.continuum.uw.edu\uwcbiddsql 
User Name: BICert
Password: BICert
Click OK and make sure you have elected to use SQL credentials, NOT Windows authentication.


 1.3 Navigator and Data Selection
The **Navigator** pane lists available objects. Tick the  tables you need (see below for tables needed. Press **Load** to ingest the data model.
 

 2. Authoring Measures with DAX


 2.1 Creating a Basic Measure
1. In Model view, select the table where you want to place the measure
2. Click New measure on the ribbon.
3. Enter the dax formula you want to use.
4. Press Enter. The measure appears under the table with a calculator icon.
 
 
 3. Designing Visualizations from Measures
3.1 To create a new visualization, expand the visualization menu on the right-hand side of the screen.
3.2 Drag the desired visualization style into the dashboard.
3.3 Drag the measure or table you would like to use onto the blank visualization style. You can use multiple visualizations if needed. Now you have a visualization created.

 4. Publishing and Data Refresh (Optional)
- Click Publish to deploy the report to the Power BI Service workspace.

 5. Conclusion
By following the workflow outlined—securely connecting to a server, encapsulating business logic in DAX measures, and binding those measures to intuitive visuals—you can build performant, maintainable Power BI reports. Mastery of these fundamentals accelerates insight generation and lays the groundwork for advanced features such as paginated reports and AI‑powered visualizations.


