Topic 1: How to Use Jupyter Notebook
Jupyter Notebook is an open-source interactive web application used for data science, machine learning, and exploratory programming. It allows users to combine code execution, rich text (via Markdown), and visualizations in a single document.

Via pip (if Python is already installed):
 
2. Launching
Open a terminal or command prompt and run:
 

This launches the Jupyter Dashboard in your default web browser.

3. How It Works: Local Web Application
Jupyter runs a local web server on your machine (usually at http://localhost:8888). While the interface appears in your browser, all code is executed locally through a Python kernel managed by the server.

You type code into notebook cells in the browser.

When you run a cell (Shift + Enter), the input is sent to the kernel.

The kernel executes the code and sends the result back to the browser.

All processing happens locally—no internet connection is required.

4. Key Features
Supports Python and other languages via kernels.

Create and run code cells or Markdown cells. Code is code and markdown is for inserting headers, titles, charts, and other non code information.
 

Easily export notebooks which contain the code  and other markdown information.

Ideal for prototyping, teaching, and reproducible research.

Topic 2: How to Create a .bacpac File in SQL Server
A .bacpac file contains a database’s schema and data in a compressed format used for backup, migration, and archiving—commonly between environments or for Azure SQL Database deployments.

Option 1: Using SQL Server Management Studio (SSMS)
Open SSMS and connect to your SQL Server instance.

Right-click the database you want to export.

Choose:
Tasks > Export Data-tier Application

Follow the wizard:

Select "Export to a .bacpac file".

Choose a save location (local or Azure).

Click Finish to generate the .bacpac.

