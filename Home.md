Welcome to the Shelby_Census_Visualization wiki!

== The Goal
The purpose of this project is to present Housing and Income data from the 2020 Shelby County, Alabama Census via SQL and Python.
https://user-images.githubusercontent.com/114033259/230258393-f70e77b3-e735-4dfd-9069-9c504112819a.png

==  Brainstorming and Investigation
I converted the raw tables to SQL-friendly format using sqlizer.io.

	To successfully implement visualization from an SQL database, I would have to import the data into Python while also importing libraries to allow for aforementioned implementation. I searched online for this missing link between SQL and Python until I came across these links from Microsoft on using Python’s Pandas data analysis library for this exact purpose.

https://learn.microsoft.com/en-us/sql/machine-learning/data-exploration/python-dataframe-pandas?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/machine-learning/data-exploration/python-plot-histogram?view=sql-server-ver16


Pandas only works with Python versions 3.7 - 3.9. For this project, I am using PyCharm 2021.3 with Python version 3.8.6. Since PyCharm was originally installed without pip or dictionary access, I had to modify the installation of 3.8.6 to have Pandas operable with my system.


To connect SQL to Python, I will have to use a connector. On MySQL’s website, there is a Python Driver developed by MySQL that will do just that.

https://www.mysql.com/products/connector/

== Visualization

After some revisions, I created the ERD and imported the tables into SQL. Afterward, I successfully visualized the data using Python.

https://user-images.githubusercontent.com/114033259/230258725-66ffbac8-6e73-4e94-9959-993aca721d02.png
=== Rent
https://user-images.githubusercontent.com/114033259/230258808-330b0b48-8950-4a0d-bd90-865ea3b362fc.png
https://user-images.githubusercontent.com/114033259/230259040-4e412cda-191a-4b00-9631-360266aef731.png

=== Household Income
https://user-images.githubusercontent.com/114033259/230258858-21f9574f-defd-404e-be00-d8e7e29a1748.png
https://user-images.githubusercontent.com/114033259/230259065-477d97c6-0212-4882-acfb-7095863afecf.png

