---
title: "Database Systems Project in Fall 2023"
excerpt: "In this project, I designed a full-stack application for a hospital using Python and a MySQL database. The front-end was completed entirely with Python and the back-end included a MySQL database system and a data pipeline in Python. Here are a couple of screenshots of the application that show the login process for a nurse and scheduling an appointment time for a patient. <br/><img src='/images/nurse1.PNG'> <br/><img src='/images/patient15.PNG'> "
collection: portfolio
---

You can view the source code of my project in the link provided. "https://github.com/dm-bit1/480_final_project".

[<i class="fab fa-github" style="color: #00008B;"></i> GitHub](https://github.com/dm-bit1/480_final_project)

In this project, I designed and implemented a database system with a graphical user interface for data entry that was used to carry out vaccination scheduling for the University of Illinois at Chicago Hospital. This project was completed to satisfy requirements for the course Database Systems at the prestigious University of Illinois at Chicago. On the database sytem side of things, my implementation included a MySQL database server for data storage. I chose to use MySQL because it has a robust RDBMS that is very fast. I used MySQL Workbench to monitor database activity and debug the application. There is a file in the GitHub repository that has a relational diagram of the database schema that was generated in MySQL Workbench. There is also a folder that has screenshots of the application. On the development side of things, I used Python's CustomTkinter to create the graphical user interface or GUI. And, I coded a data pipeline to transfer data. I.e. the data entered into the GUI was securely transferred to the database. This was accomplished using the Python MySQL connector library which required the login credentials to access the database using Python. On the testing and debugging side of things, I wrote SQL scripts and ran them in MySQL Workbench. This was an efficient way to inject data into the database and I ensured the database updated correctly in Workbench by inspecting the data.
