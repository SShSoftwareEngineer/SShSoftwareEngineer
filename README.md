<!--
**SShGitHubUser/SShGitHubUser** is a ✨ _special_ ✨ repository because its `README.md` (this file) 
appears on your GitHub profile.
-->

# Python Backend Developer & Data Engineer

I build data pipelines and backend services in Python: web scraping and ETL, task queues, databases, Docker and CI/CD.
My projects and certificates are below.

**Tech:** Python, asyncio, Celery, Redis, PostgreSQL, SQLAlchemy, FastAPI, Django, Flask, Playwright, Telethon, Pandas, Docker, GitHub Actions, pytest

## Projects

- ### [Book Scraper](https://github.com/SShSoftwareEngineer/Book-Scraper)  
  Distributed scraper for books.toscrape.com: Playwright, Celery (threads pool), Redis and PostgreSQL. Runs locally, in Docker Compose or in GitHub Actions.  
  Key features:
  - Retries only for temporary errors, browser recovery, idempotent batch upserts (the newest scrape wins), a run summary with exit codes 0 / 1 / 2
  - Typed PostgreSQL schema with CHECK rules, migrations under Alembic
  - Hardened Docker images (non-root, read-only filesystem, healthchecks), published to GHCR by CI
  - 322 unit tests plus integration tests on real Chromium, Redis and PostgreSQL (testcontainers), about 95% coverage, pylint and mypy in CI  

  Stack: Python 3.14, Playwright, Celery, Redis, PostgreSQL, Alembic, pydantic, Docker, Poetry, pytest, GitHub Actions
####
- ### [Telegram Saver](https://github.com/SShSoftwareEngineer/Telegram_Saver)  
  Personal archive of Telegram messages and media with a local web interface: pick what to keep, search and tag it, export it.  
  Key features:
  - Telethon client with its asyncio loop in a background thread, FastAPI routes and vanilla JavaScript
  - SQLAlchemy 2 over SQLite, schema versioned with Alembic (applied at the start, with a backup first)
  - Search by chat, date, text and tags; saved and exported messages are readable as HTML pages without the application
  - Safety: local address only, cross-site requests rejected, deletion only in "Saved Messages" after a confirmation
  - 650+ tests with Telegram mocked, mypy and pylint in CI on Ubuntu and Windows  

  Stack: Python 3.14, Telethon, FastAPI, SQLAlchemy, Alembic, SQLite, Jinja2, JavaScript, Poetry, pytest, GitHub Actions
####
- ### [Job Posting Parser](https://github.com/SShSoftwareEngineer/Job_Posting_Parser)  
  Multi-source job market intelligence system for automated vacancy data collection and analysis.  
  Key features:
  - Dual-source data extraction: Telegram channels (Telethon) + Email newsletters (IMAPClient)
  - Two-stage parsing: initial posts + full vacancy details from website links (BeautifulSoup, AIOHTTP)
  - Comprehensive data extraction: 18+ parameters per vacancy (position, salary, tech stack, location, experience, company details, etc.)
  - Concurrent scraping with rate limiting (AsyncIO Semaphore) to avoid blocking
  - Structured storage: SQLAlchemy ORM with SQLite (PostgreSQL-ready architecture)
  - Excel reporting with Pandas for stakeholder analysis  
  Use case: Job market trend analysis, salary benchmarking, technology demand tracking, career planning
  Impact:
  - Analyzed 3800+ job postings from multiple sources
  - 18 extracted fields enable multi-dimensional filtering and analysis
  - Identified salary trends, in-demand technologies, and remote work patterns  
####
- ### [Coop Manager](https://github.com/SShSoftwareEngineer/Coop_Manager.git)  
  Database design and Django backend for cooperative organization management system (garage cooperative case study).  
  Architecture & Data Model:
  - Designed normalized database schema with 8 interconnected models: Estate (garages, storage units, annexes), Person (members, family, tenants), Address, Contact, Relation (ownership, family ties, rental agreements)
  - Django ORM implementation with many-to-many and foreign key relationships
  - Flexible data model supports multiple property types and complex member relationships
  - SQLite (development), PostgreSQL-ready architecture  
  Current implementation:
  - Admin interface for member and property management (Django Admin)
  - Basic HTML templates for data viewing
  - CRUD operations via admin panel
  - Property assignment to members and related persons (family, tenants)  
  Use case: Digital transformation for cooperative administration, designed as universal solution applicable to garage, housing, or agricultural cooperatives  
  Project status: MVP/proof-of-concept demonstrating database architecture and Django backend capabilities

## Certificates

- [Google AI Professional Certification](https://www.coursera.org/account/accomplishments/specialization/09I8Z7VLTTOC)  


- [Python Developer Diploma](https://testprovider.com/ru/search-certificate/TP75891538D)
    - [Python Advanced](https://testprovider.com/ru/search-certificate/TP22720228)
    - [Databases. PostgreSQL](https://testprovider.com/ru/search-certificate/TP96877762)
    - [Git](https://testprovider.com/ru/search-certificate/TP29442845)
    - [Django Starter](https://testprovider.com/ru/search-certificate/TP42857906)


- [Docker](https://testprovider.com/ru/search-certificate/TP91237119)


- [HTML5&CSS3 Starter](https://testprovider.com/ru/search-certificate/TP24404857)


- [JavaScript Starter](https://testprovider.com/ru/search-certificate/TP13025243)


- [C++ Starter](https://testprovider.com/ru/search-certificate/TP07430920)

## Courses

ITVDN & CyberBionic Systematics  
[Python Developer](https://github.com/Studies-in-specialty-Python-Developer)
<details>
  <summary>Python Developer Study Program</summary>

* <b>Python</b>

1. Introduction to Python
2. Primitive data types and variables
3. Conditional constructions
4. Cyclic constructions
5. Sequences
6. Lists
7. Sets and mapping
8. Functions, part 1
9. Functions, part 2
10. PEP8
11. OOP. Classes, attributes, methods, constructor
12. OOP. Inheritance and abstraction
13. OOP. Encapsulation and polymorphism
14. Exceptions and their handling
15. Introspection and reflection
16. Iterators
17. Generators
18. Work with files
19. Modules and packages
20. Regular expressions
21. Elements of functional programming
22. Working with the network
23. Data warehouses
24. SQLite. Syntax and queries
25. Asynchronous programming in Python
26. Multithreaded programming in Python
27. Typed Python. Unit Testing
28. Practical lesson. Scraping
29. Practical lesson. SQLite
30. Virtual environments

* <b>Git</b>

1. Git Basics
2. Repository publication
3. IDE integration

* <b>Databases. PostgreSQL</b>

1. Creating infrastructure
2. Basic PostgreSQL data types and simple queries
3. Joining of tables (JOIN) and subqueries
4. Other objects of databases: views and functions
5. Database design. DDL - managing databases and database objects

* <b>Django Starter</b>

1. Introduction to Django
2. Routing
3. Templates and mappings
4. The models
5. The forms
6. Django ORM and admin panel
7. Django and REST. REST Overview, Django Rest Framework Overview
8. Django application deployment
9. Security in Django
10. Practical lesson. A ToDo list creation

</details>


ITVDN & CyberBionic Systematics  
Docker
<details>
  <summary>Docker Study Program</summary>

1. Introduction to Docker
2. Creation of a Docker image 
3. Running web-application in Docker
4. Orchestration in Docker
5. Docker tools

</details>

[![SShSoftwareEngineer profile views](https://u8views.com/api/v1/github/profiles/126820296/views/day-week-month-total-count.svg)](https://u8views.com/github/SShSoftwareEngineer)