# CS 340 Portfolio – Client/Server Development

**Student:** Nikita Simon  
**Course:** CS 340 – Client/Server Development  
**Project:** Grazioso Salvare Animal Shelter Dashboard

## Project Overview

This repository contains my Project Two submission for CS 340. The project involved developing an interactive dashboard for Grazioso Salvare, an organisation that works with animal shelters to identify dogs suitable for different rescue operations.

The dashboard connects to a MongoDB database containing animal shelter records through a reusable Python CRUD module. Users can select different rescue categories, view matching animal records in a data table, examine a breed distribution chart, and locate animal records geographically using an interactive map.

## Reflection

### 1. How do you write programs that are maintainable, readable, and adaptable?

I approach maintainable programming by separating responsibilities, using descriptive names, and organising code into reusable components. My work on the CRUD Python module in Project One demonstrated the importance of this approach. Rather than writing separate database operations directly into the dashboard, I developed a module with methods for creating, reading, updating, and deleting records. This allowed the same database functionality to be reused in Project Two without duplicating the underlying logic.

One advantage of this structure was that database operations could be tested and modified independently of the dashboard. It also made troubleshooting easier because I could isolate whether an issue originated in the database connection, a CRUD operation, or the dashboard itself. In the future, I could adapt this module for other applications that require database access, such as inventory management systems, record-keeping applications, or other services that retrieve and modify information stored in MongoDB.

### 2. How do you approach a problem as a computer scientist?

I approach problems by identifying the requirements, examining the available information, and dividing the work into smaller tasks that can be implemented and tested individually. For the Grazioso Salvare project, I first considered the organisation's requirements and how its rescue categories could be translated into database queries. I then worked on connecting those queries to the dashboard so that the displayed records, chart, and map would respond to the user's selections.

This project differed from some of my previous assignments because it required several components to work together. I had to consider database structure, Python functionality, user interaction, data presentation, and geographical information as parts of one application. Troubleshooting also required examining how information moved between the database, CRUD module, and dashboard rather than treating each component as an isolated task.

For future client requests, I would begin by clarifying the information the client needs, the operations they must perform, and the way they intend to use the resulting application. I would then identify an appropriate data structure, establish the required database operations, and test them before integrating the user interface. This would help ensure that the database supports the client's actual requirements and can accommodate changes as those requirements develop.

### 3. What do computer scientists do, and why does it matter?

Computer scientists analyse problems and develop computational solutions that help individuals and organisations process information, automate tasks, and make informed decisions. Their work matters because software and information systems can make complex processes more accessible, organised, and manageable.

The Grazioso Salvare dashboard demonstrates how these principles can be applied to an organisation's everyday work. Instead of manually examining large collections of animal records, users can filter the database according to specific rescue criteria and examine the matching results through a table, chart, and map. This makes it easier to identify suitable animals and understand where they are located.

Developing this application also demonstrated that a useful software solution involves more than making the code execute correctly. It must present information in a way that supports the people using it and address the practical requirements of the organisation. I would like to continue developing applications that solve practical problems and make information and services easier to access.

## Repository Contents

- **ProjectTwoDashboard.ipynb** – Final interactive dashboard implementation.
- **CS340_ProjectTwo_README.docx** – Project Two documentation.

## Technologies Used

- Python
- MongoDB
- PyMongo
- Dash and JupyterDash
- Plotly
- Dash Leaflet
- Pandas

## Author

Nikita Simon  
Computer Science Student  
Southern New Hampshire University
