There are many ways to access the information in AACT; the tool you use depends on your research goals as well as your level of expertise with alternative technologies.  

### Database Client Tools
AACT is a relational database, so one of the simplest approaches is to point a database client tool (that sits on your local machine) to the AACT database in the cloud.  If you're comfortable with SQL, you can refer to the schema and immediately start perusing the data. If you're SQL skills are more basic, feel free to refer to some of these sample SQL queries  to get started.  

*  PostgreSQL Master
*  [pgAdmin](https://www.pgadmin.org/)
*  [Aqua Data Studio](http://www.aquafold.com/aquadatastudio.html)
*  [Toad](https://www.toadworld.com/products/toad-for-mysql/f/22/t/8505)

### Visualization Tools
One of the greatest benefits of having the AACT database available in the cloud is that a number of visualization tools allow you to download a postgres driver and then enter AACT database credentials as a data source in a visualization tool, and the tool then sees all the tables as though they were spreadsheets on the local machine.

*  [Tableau Public](https://public.tableau.com/s/)
*  [Tableau](http://get.tableau.com/trial/tableau-software.html?cid=701600000005cS4&ls=Paid%20Search&lsd=Google%20AdWords%20-%20Tableau%20-%20Free%20Trial&adgroup=Tableau%20-%20Brand%20Core%20(Exact)&kw=tableau&adused=98806115295&distribution=search&kcid=558d2803-60a2-4cc1-8b3b-cb1f5e21fe4f&gclid=Cj0KEQjw7LS6BRDo2Iz23au25OQBEiQAQa6hwO13yINwXj7u8NF35fSrj-9AGMwb1aUUMVdfNCjsnEMaArq28P8HAQ)
*  [Microsoft Power BI](https://powerbi.microsoft.com/en-us/)

### Develop Web Sites

If you know a bit about developing websites, you can find a number of free visualization tools that can be used to create useful, custom websites.

*  [D3](https://d3js.org/)
*  [Google Charts](https://developers.google.com/chart/)

### Create Your Own Instance of the Database

*  Install postgres and retrieve a copy of the AACT database
*  Retrieve the AACT source code and populate a database from ClinicalTrials.gov
