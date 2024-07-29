# How to Migrate the Database

## Why does it matter?
Database migration, or changing the schema, always carries a certain amount of risk in a production system. This document is intended to highlight the specific risks of changing a database used by two different applications.

## Architectural Evolution
At the time of writing, the Challenge portal is built on the Elixir/Phoenix stack. The end state of the application will be to retire the Phoenix app and run everything on Rails. Until that is achieved, there will be an indefinite period where two applications work in tandem to deliver the full set of features.

### Two Applications
1. Challenge Portal (Manage Challenges & Submissions)
2. Challenge Platform (Evaluation & Submission)

## Zero downtime deployment
The site aims to achieve zero downtime for regular operations such as data migration. This imposes certain restrictions on what is possible and how to accomplish the desired schema changes.

### Both Applications
Specifically, any changes that are destructive of existing data are not allowed until _all applications_ have been update to remove their dependence on that data.

### Destructive Operations
1. Dropping a table
1. Removing a column
1. Renaming a table
1. Renaming a column
1. Changing the data type of a column

### Non-destructive Operations
1. Adding a new table
1. Adding a new column

## Plan for Destructive Operations
If the data is not being actively used in the current app version, with any destructive operation, consider the following:
1. **API stability** - consider whether older clients, whether browser- or mobile-based, might not be updated at the same time as the deployed backend server, and handle any related errors appropriately.
1. **Backup processes** - some scripts or backup systems might depend on specific tables or columns to be present
1. **External systems** - are there any external systems that might export or import the data?
1. **Historical data** - If the table could be useful for understanding the system in the future, and does not add significant storage costs, it can be retained with little cost. Provide documentation about the decision to retain historical data and the context of its usage at the time it was retired.

### Dropping a table
In order to drop a table, first ensure that the table is not being used or referenced anywhere in the application(s). If the data is being used, first deploy changes that remove those dependencies. If the data is required but no longer needs to be updated or used in any SQL queries, it might be converted into a static file format such as JSON or stored in some other document storage solution. In the case of APIs that must be maintained for backwards compatibility on older clients, this static data can be used in lieu of the table reference.

Once that is complete, you can drop the table. Create a new migration on the Rails app and run it on the next deployment.

### Removing a column
In order to remove a column, first ensure that the column is not being used or referenced anywhere in the application(s). If the data is being used, first deploy changes that remove those dependencies. A default value representing empty data can be added to legacy APIs to maintain backwards compatibility.

Once that is complete, you can remove the column. Create a new migration on the Rails app and run it on the next deployment.

## Plan for Non-destructive Operations