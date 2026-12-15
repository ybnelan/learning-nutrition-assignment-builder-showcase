# Learning Nutrition Assignment Builder

A full-stack, AI-powered educational application designed to help teachers generate personalized student assignments based on individual learning gaps and misconceptions.

Developed collaboratively with a University of Florida research advisor and a team of five developers.

## Project Overview

The Learning Nutrition Assignment Builder is an educational application that leverages large language models (LLMs) to analyze educational problems, identify common student misconceptions, and organize questions according to their relevance to specific learning gaps.

The platform enables teachers to generate targeted practice assignments by matching educational problems with students' individual learning needs.

## Key Features

- **Automated Problem Classification:** Uses LLM-powered analysis to categorize educational problems according to common student misconceptions.
- **Learning Gap Alignment:** Assigns nutrition ratings to problems based on their relevance to particular learning gaps.
- **Personalized Assignment Generation:** Matches students' learning needs with appropriately categorized educational problems.
- **Assignment Export:** Allows teachers to generate and download targeted practice assignments.
- **Educational Content Collection:** Uses Python and BeautifulSoup to scrape publicly available problems from Illustrative Mathematics for classification and retrieval.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| AI Integration | UF Navigator LLM Infrastructure, REST APIs |
| Data Processing | Python, BeautifulSoup |

## System Architecture

The application consists of several interconnected components:

1. **Frontend:** React-based interface through which teachers interact with the application and generate assignments.
2. **Backend:** Node.js and Express server responsible for application logic, API requests, and frontend integration.
3. **Database:** MongoDB stores educational problems and associated classification data.
4. **LLM Integration:** UF Navigator's LLM infrastructure processes educational problems to identify misconceptions and assign nutrition ratings.
5. **Data Collection:** Python and BeautifulSoup are used to collect educational problems from publicly available resources.

See [System Architecture](docs/architecture.md) for additional details.

## Application Screenshots

Screenshots demonstrating the application's interface and core functionality.

*Screenshots will be added here.*

## My Contributions

Collaborated with a team of five developers and a University of Florida research advisor to develop a full-stack educational application.

My contributions included:

- Developing application functionality across the React frontend and Node.js/Express backend.
- Integrating LLM API calls to automate educational problem classification and nutrition rating assignments.
- Integrating MongoDB to support the storage and organization of educational problems and classification data.
- Implementing functionality to match student learning needs with appropriately categorized problems.
- Developing Python-based web scraping functionality using BeautifulSoup to collect educational problems for automated classification and retrieval.

## Project Context

Developed as part of a collaborative research project at the University of Florida.

This repository serves as a public-facing project showcase. The original application source code and research materials remain private.

---

**Technologies:** React · Node.js · Express · MongoDB · Python · BeautifulSoup · LLM APIs
