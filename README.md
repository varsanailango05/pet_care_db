# Pet Adoption & Veterinary Care Management Database


A relational database management system designed to streamline animal shelter operations, pet adoptions, veterinary care, medication inventory, and billing. The system integrates real-world data from the Austin Animal Center with Python-generated synthetic data and provides an interactive Streamlit application for database management and analytics.


Technologies Used

Database: MySQL

Programming: Python, SQL

Application: Streamlit

Libraries: SQLAlchemy, MySQL Connector, Faker

Version Control: Git, GitHub

Key Features

Animal shelter intake and outcome management

Adoption application processing and approval

Veterinary appointment scheduling

Vaccination and medical record management

Medication inventory and prescription management

Invoice and payment management

Shelter and revenue analytics

Interactive Streamlit application

Database Architecture

The database follows Third Normal Form (3NF) design principles to minimize redundancy and maintain data integrity.

Primary keys, foreign keys, unique constraints, and check constraints enforce relationships and business rules across the database.

Data Engineering

Imported real-world animal shelter records from the Austin Animal Center dataset.

Cleaned and transformed raw CSV data using SQL staging tables.

Generated synthetic adoption, veterinary, and billing records using Python and Faker.

Populated 18 relational tables with over 68,000 records.

Transaction Management and Concurrency Control

Adoption operations use transactions to ensure that application approval, adoption creation, and animal status updates are completed atomically.

ACID transaction management

COMMIT and ROLLBACK mechanisms

Row-level locking using SELECT FOR UPDATE

READ COMMITTED isolation level

Prevention of duplicate adoptions under concurrent requests

Concurrency tests were conducted using multiple MySQL sessions to validate transaction isolation and data consistency.

Advanced SQL Analytics

The project implements analytical queries using:

Common Table Expressions (CTEs)

Multi-table JOIN operations

Aggregate functions

GROUP BY and HAVING

Window functions

Revenue and shelter stay analysis

Application Interface

The Streamlit application provides an interactive interface for managing adoption applications, scheduling veterinary appointments, managing medication inventory, and viewing analytical reports.

Repository Structure

pet-care-db/
├── .streamlit/
├── Data/
├── database/
├── queries/
├── testing/
├── transactions/
├── app.py
├── er_diagram.png
├── test_results.txt
├── .gitignore
└── README.md

Installation and Setup

Prerequisites

MySQL Server 8.0+

Python 3

pip

Git

Clone the Repository

git clone https://github.com/varsanailango05/pet-care-db.git
cd pet-care-db

Install Dependencies

pip install sqlalchemy mysql-connector-python faker streamlit pandas

Initialize the Database

mysql -u root -p --local-infile=1

CREATE DATABASE IF NOT EXISTS pet_care_db;
USE pet_care_db;

source database/create_database.sql;
source Data/import_dataset.sql;
source Data/clean_data.sql;

Ensure the dataset path in the import script matches your local environment before importing.

Generate Synthetic Data

python3 Data/generate_data.py
python3 Data/generate_adoption_applications.py
python3 Data/generate_adoptions.py

Additional veterinary and billing data generation scripts are available in the Data directory.

Launch the Application

streamlit run app.py
