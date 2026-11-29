# Oracle Internal Simulator

**Understand how Oracle processes and optimizes SQL queries ---
visually.**

Oracle Internal Simulator is an interactive educational tool that
visualizes how Oracle Database processes SQL statements and determines
execution plans.

![How to work](oracleSimulator.gif)

Users can enter an Oracle SQL statement and explore its processing
workflow through a custom-built SQL parser and a frontend simulation
engine. The simulator demonstrates concepts such as parsing, access path
generation, optimizer statistics, and Cost-Based Optimization (CBO).


![How to work](learningbook.gif)
The project also includes dedicated learning pages that explain the
underlying database concepts in greater detail.

Rather than presenting Oracle query processing as text alone, this
project makes the concepts easier to explore through interactive
visualizations.

Deployed at: https://main.d14nh6iwz3vi8i.amplifyapp.com/


------------------------------------------------------------------------

## Overview

When Oracle receives a SQL statement, it processes the statement through
several stages. These include parsing, optimization, row source
generation, and execution. During optimization, Oracle evaluates
possible execution plans using information such as available access
paths and optimizer statistics.

Oracle Internal Simulator models key parts of this workflow in the
browser. Its own SQL parser analyzes the user's input, and the
simulation logic uses that parsed representation to demonstrate Oracle
concepts.

**Project objectives:** - Implement a custom SQL parser for analyzing
user-entered SQL statements. - Visualize the major stages of Oracle SQL
processing. - Demonstrate how access paths can be considered for
database operations. - Explain how table, column, and index statistics
affect optimization. - Illustrate how the Cost-Based Optimizer evaluates
candidate execution plans. - Connect interactive exploration with
detailed learning materials.

## Features

### 1. Custom SQL Parser

The project includes a SQL parser implemented specifically for this
simulator.

-   Analyzes SQL statements entered by the user.
-   Converts supported SQL syntax into a structured representation for
    subsequent simulation.
-   Provides the input structure used by the query-processing
    visualization.

The parser is an independent implementation informed by Oracle SQL
syntax and official documentation. It is not Oracle's proprietary parser
and does not claim complete compatibility with every Oracle SQL feature.

  -----------------------------------------------------------------------

### 2. Interactive Learning Materials

The **Go to Learning Guide** feature takes users from the simulator to
dedicated learning pages.

Each learning page provides a deeper explanation of the corresponding
Oracle database concepts, including:

-   Conceptual explanations.
-   Internal processing principles.
-   Optimization mechanisms.
-   Related database concepts.

This creates a learning flow from interactive exploration to more
detailed technical study.
  -----------------------------------------------------------------------

### 3. Oracle Documentation-Based Simulation

The parser design, simulation logic, and educational content are based
on the official Oracle Database documentation (2026 version).

The project aims to translate documented Oracle concepts into an
understandable, interactive model. The simulation is an educational
representation, not a reproduction of Oracle Database's proprietary
implementation.
  -----------------------------------------------------------------------

### 4. Multilingual Support

- Supports both Korean and English.
- Users can switch between Korean and English.

------------------------------------------------------------------------

## How It Works

The application processes user input entirely in the frontend.

``` text
┌─────────────────────────────────────────────┐
│                    User                     │
└──────────────────────┬──────────────────────┘
                       │ SQL statement
                       ▼
┌─────────────────────────────────────────────┐
│              Custom SQL Parser              │
│                                             │
│  - SQL syntax analysis                      │
│  - Structured query representation         │
└──────────────────────┬──────────────────────┘
                       │ Parsed representation
                       ▼
┌─────────────────────────────────────────────┐
│             Simulation Engine               │
│                                             │
│  - Parsing concepts                         │
│  - Access path modeling                     │
│  - Optimizer statistics                     │
│  - Cost-Based Optimization modeling         │
│  - Execution plan construction              │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│          Interactive Visualization          │
│                                             │
│  - Processing stages                        │
│  - Candidate access paths                   │
│  - Optimizer decisions                      │
│  - Execution plan                           │
└─────────────────────────────────────────────┘

             ┌──────────────────────┐
             │    Learning Pages    │
             │ Detailed explanations│
             └──────────────────────┘
```

## Architecture

Oracle Internal Simulator is a frontend-only Single Page Application
(SPA).

There is no backend server and no connection to an actual Oracle
Database instance. SQL parsing, simulation, and visualization are
performed within the frontend application.

### Technology Stack
```
  Category              Technology
  --------------------- -------------------------------
  Language              TypeScript
  UI Framework          React
  Build Tool            Vite
  Architecture          Single Page Application (SPA)
  Backend               None (Frontend-only)
  Database Connection   None

------------------------------------------------------------------------
```
## Getting Started

### Prerequisites

-   Node.js
-   npm

### Installation

Clone the repository:

``` bash
gh repo clone woongbeee/oracleInternalSimulator
```

Install dependencies:

``` bash
npm install
```

Start the development server:

``` bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

### Production Build

``` bash
npm run build
```

------------------------------------------------------------------------

## Learning Goals

This project explores the concepts behind Oracle SQL processing and
query optimization.

Topics include:

-   SQL parsing and query structure.
-   Oracle SQL syntax and statement analysis.
-   Access paths, including table scans and index access.
-   Table, column, and index statistics.
-   Cost-Based Optimizer principles.
-   Execution plan generation and interpretation.
-   The relationship between database statistics, access paths, and
    optimization decisions.

By connecting these concepts in an interactive environment, the project
aims to help developers and database learners build a clearer mental
model of query optimization.

------------------------------------------------------------------------

## Documentation References

The parser design, simulation concepts, and learning materials are based
on the official Oracle Database documentation.

-   [Oracle Database 26ai --- SQL
    Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/sql.html)
-   [Oracle Database
    Documentation](https://docs.oracle.com/en/database/)

For more detailed information, refer to the relevant Oracle Database
Concepts and SQL Tuning Guide sections.

------------------------------------------------------------------------

## Scope and Limitations

Oracle Internal Simulator is an educational project. It is important to
distinguish the simulator's model from the behavior of a running Oracle
Database.

-   The SQL parser is independently implemented; it is not Oracle's
    internal parser.
-   Parser support is limited to the SQL syntax implemented by this
    project.
-   The simulation models documented Oracle concepts; it does not
    reproduce the proprietary optimizer implementation.
-   The application does not connect to an Oracle Database instance or
    execute SQL against a real database.
-   Simulated access paths, cost estimates, and execution plans should
    not be treated as actual Oracle execution results.

------------------------------------------------------------------------

## Disclaimer

Oracle Internal Simulator is an independent educational project and is
not affiliated with, endorsed by, or officially supported by Oracle
Corporation.

Oracle and Oracle Database are trademarks of Oracle Corporation.

------------------------------------------------------------------------
