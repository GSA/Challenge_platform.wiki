# How to Migrate the Database

## Why does it matter?
Database migration, or changing the schema, always carries a certain amount of risk in a production system. This document is intended to highlight the specific risks of changing a database used by two different applications.

## Architectural Evolution
At the time of writing, the Challenge portal is built on the Elixir/Phoenix stack. The end state of the application will be to retire the Phoenix app and run everything on Rails. Until that is achieved, there will be an indefinite period where two applications work in tandem to deliver the full set of features.

## Zero downtime deployment
The site aims to achieve zero downtime for regular operations such as data migration. This imposes certain restrictions on what is possible and how to accomplish the desired schema changes.

### All applications
Specifically, any changes that are destructive of existing data are not allowed until _all applications_ have been update to remove their dependence on that data.

### Destructive Operations
1. Dropping a table
2. Dropping a column
3. Renaming a table
4. Renaming a column
5. Changing the data type of a column
