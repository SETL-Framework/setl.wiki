# SETL

**SETL** (Spark ETL, pronounced "settle") is an open-source Spark ETL framework that helps developers to structure ETL projects, modularize data transformation components and speed up the development.

"**Data scientists' code**" may be one of the most popular jokes on data scientists. As data scientists may not have a solid software engineering background, the quality of their code could vary a lot, which causes issues of reusability and maintainability in a production environment.

The initial idea of this project is to provide general coding guidelines and useful tools for all the ETL projects that use Apache Spark. We'd like to help all the data scientists and data analysts to well structure their code but with the least impact on the existing codebase. We want also to help them by removing all the non-business related code so that they can focus only on the core business logic, which is the most important part of an ETL project.

The target user groups of this framework are developers who use Apache Spark with relational databases or NoSQL DB like Cassandra and DynamoDB, etc. I hope this framework could reduce the amount of non-business related code in your project.

In this project, the following tools are provided:
- A general structure of ETL workflow: **Pipeline**, **Stage**
- A standardized Data Access Layer API: **Connector**, **Repository**
- A standardized Data Transformation Layer API: **Factory**, **Transformer**
- And other utilities to make the life easier

## Table of contents

- [Quick start](Quick-Start)
- [Setl](Setl)
- Data Access Layer
  - [Connector](Connector)
    - [FileConnector](Connector#fileconnector)
    - [DBConnector](Connector#dbconnector)
  - [Repository](Repository)
  - [SparkRepositoryAdapter](SparkRepositoryAdapter)
  - [ConnectorBuilder](ConnectorBuilder)
  - [SparkRepositoryBuilder](SparkRepositoryBuilder)
- Data Transformation API
  - [Transformer](Transformer)
  - [Factory](Factory)
- Workflow Management
  - [Stage](Stage)
  - [Pipeline](Pipeline)
  - [Pipeline execution optimization (preliminary feature)](PipelineOptimizer)
- Utilities
  - [Annotations](Annotations)
  - [SparkSession builder](SparkSessionBuilder)
  - [ConfigLoader](ConfigLoader)
  - [DateUtils](DateUtils)
  - [Condition](Condition)
- Developper
  - [StructAnalyser](StructAnalyser)
  - [SchemaConverter](SchemaConverter)
  - [PipelineInspector](PipelineInspector)
  - [PipelineOptimizer](PipelineOptimizer)
  - [DeliverableDispatcher](DeliverableDispatcher)
  - [Read cache strategy](SparkRepository-caching)
  - [Logging](Logging)




