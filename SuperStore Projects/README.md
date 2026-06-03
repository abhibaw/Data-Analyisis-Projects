<div align="center">

<h1>📊 Sales Analytics Pipeline</h1>

<h3>End-to-End Data Analytics Project using Python, SQL, SQLite & Power BI</h3>

<p>
<img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?style=for-the-badge&logo=python">
<img src="https://img.shields.io/badge/SQL-Analytics-green?style=for-the-badge&logo=mysql">
<img src="https://img.shields.io/badge/SQLite-Database-lightblue?style=for-the-badge&logo=sqlite">
<img src="https://img.shields.io/badge/PowerBI-Dashboard-yellow?style=for-the-badge&logo=powerbi">
<img src="https://img.shields.io/badge/ETL-Pipeline-red?style=for-the-badge">
</p>

</div>

<hr>

<h2>🚀 Project Overview</h2>

<p>
This project demonstrates an end-to-end Sales Analytics Pipeline built using Python, Pandas, SQLite, SQL, and Power BI.
The objective is to extract raw sales data, transform and clean it using Python, load it into a SQL database, perform business analysis using SQL queries, and create interactive Power BI dashboards for decision-making.
</p>

<hr>

<h2>🏗️ Project Architecture</h2>

<pre>
Raw CSV Dataset
        ↓
Python (Pandas)
        ↓
Data Cleaning & Transformation
        ↓
Feature Engineering
        ↓
SQLite Database
        ↓
SQL Analysis
        ↓
Power BI Dashboard
</pre>

<hr>

<h2>🛠️ Technology Stack</h2>

<table>
<tr>
<th>Technology</th>
<th>Purpose</th>
</tr>

<tr>
<td>Python</td>
<td>Data Processing</td>
</tr>

<tr>
<td>Pandas</td>
<td>Data Cleaning & Transformation</td>
</tr>

<tr>
<td>NumPy</td>
<td>Numerical Operations</td>
</tr>

<tr>
<td>SQLite</td>
<td>Database Storage</td>
</tr>

<tr>
<td>SQL</td>
<td>Business Analysis</td>
</tr>

<tr>
<td>Jupyter Notebook</td>
<td>Development Environment</td>
</tr>

<tr>
<td>Power BI</td>
<td>Dashboard Development</td>
</tr>

<tr>
<td>GitHub</td>
<td>Version Control & Portfolio</td>
</tr>

</table>

<hr>

<h2>📂 Dataset Information</h2>

<ul>
<li><strong>Dataset:</strong> Sample Superstore Dataset</li>
<li><strong>Records:</strong> 9,994</li>
<li><strong>Columns:</strong> 21</li>
</ul>

<p>The dataset contains:</p>

<ul>
<li>Orders</li>
<li>Customers</li>
<li>Products</li>
<li>Sales</li>
<li>Profit</li>
<li>Discounts</li>
<li>Categories</li>
<li>Regions</li>
</ul>

<hr>

<h2>🔄 ETL Process</h2>

<h3>Extract</h3>

<ul>
<li>Imported CSV file using Pandas</li>
<li>Loaded sales transaction data into DataFrame</li>
</ul>

<h3>Transform</h3>

<ul>
<li>Validated data quality</li>
<li>Checked null values</li>
<li>Checked duplicate records</li>
<li>Converted Order Date and Ship Date to DateTime</li>
<li>Created Year, Month and Quarter columns</li>
</ul>

<h3>Load</h3>

<ul>
<li>Loaded transformed data into SQLite Database</li>
<li>Created SQL table for business analysis</li>
</ul>

<hr>

<h2>📈 Business KPIs</h2>

<table>
<tr>
<th>KPI</th>
<th>Value</th>
</tr>

<tr>
<td>Total Sales</td>
<td>$2,297,200.86</td>
</tr>

<tr>
<td>Total Profit</td>
<td>$286,397.02</td>
</tr>

<tr>
<td>Total Orders</td>
<td>5,009</td>
</tr>

<tr>
<td>Profit Margin</td>
<td>12.47%</td>
</tr>

</table>

<hr>

<h2>🔍 Key Business Insights</h2>

<h3>Sales by Category</h3>

<table>
<tr>
<th>Category</th>
<th>Sales</th>
</tr>

<tr>
<td>Technology</td>
<td>$836,154</td>
</tr>

<tr>
<td>Furniture</td>
<td>$741,999</td>
</tr>

<tr>
<td>Office Supplies</td>
<td>$719,047</td>
</tr>

</table>

<br>

<h3>Profit by Category</h3>

<table>
<tr>
<th>Category</th>
<th>Profit</th>
</tr>

<tr>
<td>Technology</td>
<td>$145,455</td>
</tr>

<tr>
<td>Office Supplies</td>
<td>$122,491</td>
</tr>

<tr>
<td>Furniture</td>
<td>$18,451</td>
</tr>

</table>

<br>

<h3>Regional Sales Performance</h3>

<table>
<tr>
<th>Region</th>
<th>Sales</th>
</tr>

<tr>
<td>West</td>
<td>$725,458</td>
</tr>

<tr>
<td>East</td>
<td>$678,781</td>
</tr>

<tr>
<td>Central</td>
<td>$501,240</td>
</tr>

<tr>
<td>South</td>
<td>$391,722</td>
</tr>

</table>

<hr>

<h2>🏆 Top Revenue Customer</h2>

<p>
<strong>Sean Miller</strong> generated <strong>$25,043.05</strong> in revenue and was the highest-value customer.
</p>

<hr>

<h2>📊 Power BI Dashboard</h2>

<h3>Executive Dashboard Features</h3>

<ul>
<li>Total Sales KPI</li>
<li>Total Profit KPI</li>
<li>Total Orders KPI</li>
<li>Profit Margin KPI</li>
<li>Sales by Category</li>
<li>Sales by Region</li>
<li>Monthly Sales Trend</li>
<li>Top Customers Analysis</li>
<li>Interactive Slicers</li>
</ul>

<hr>

<h2>📸 Dashboard Screenshots</h2>

<p align="center">

<img src="https://raw.githubusercontent.com/abhibaw/Data-Analyisis-Projects/refs/heads/main/SuperStore%20Projects/Dashboard%20Screenshots.png" width="90%">

<!-- <br><br>

<img src="https://raw.githubusercontent.com/abhibaw/Data-Analyisis-Projects/refs/heads/main/SuperStore%20Projects/Dashboard%20Screenshots.png" width="90%">  -->

</p>

<!-- <p>
Replace the image names above with your actual dashboard screenshots.
</p> -->

<hr>

<h2>📁 Project Structure</h2>

<pre>
Sales-Analytics-Pipeline
│
├── Data
│   └── SampleSuperstore.csv
│
├── Notebook
│   └── Sales_Analytics.ipynb
│
├── Database
│   └── sales.db
│
├── PowerBI
│   └── Sales_Dashboard.pbix
│
├── Screenshots
│   ├── dashboard_page1.png
│   └── dashboard_page2.png
│
└── README.md
</pre>

<hr>

<h2>💡 Skills Demonstrated</h2>

<ul>
<li>Data Cleaning</li>
<li>Data Transformation</li>
<li>Feature Engineering</li>
<li>SQL Querying</li>
<li>ETL Development</li>
<li>Data Analysis</li>
<li>Business KPI Reporting</li>
<li>Dashboard Development</li>
<li>Data Visualization</li>
</ul>

<hr>

<h2>🔮 Future Improvements</h2>

<ul>
<li>Automate ETL process using Python scripts</li>
<li>Schedule data refresh using Windows Task Scheduler</li>
<li>Migrate from SQLite to SQL Server</li>
<li>Add incremental data loading</li>
<li>Create advanced DAX measures</li>
</ul>

<hr>

<h2>👨‍💻 Author</h2>

<h3>Abhishek Bawane</h3>

<p>
Data Analyst Aspirant | Power BI Developer | Control & Automation Engineer
</p>

<p>
Linkedin: https://www.linkedin.com/in/abhishekbawane/
<br><br>
Github:https://github.com/abhibaw
</p>

<hr>

<div align="center">

⭐ If you found this project useful, please consider giving it a star.

</div>
