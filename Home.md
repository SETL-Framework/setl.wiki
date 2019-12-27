# SETL

"**Data scientists' code**" may be one of the most popular jokes on data scientists. As data scientists may not have a solid software engineering background, the quality of their code may vary a lot, which causes issues of reusability and maintainability in a production environment.

The initial idea of this project is to provide general coding guidelines and useful tools for all the ETL projects that use Apache Spark. We'd like to help all the data scientists and data analysts to well structure their code but with the least impact on the existing codebase. We want also to help them by removing all the non-business related code so that they can focus only on the core business logic, which is the most important part of an ETL project.

The target user groups of this framework are data analysts/scientists who work with Apache Spark, Hadoop, SQL DB, AWS, etc. I hope this framework could reduce the amount of non-business related code in your project.

In this project, the following tools are provided:
- A general Data Access Layer abstraction: **Connector**, **Repository**
- A standardized API for general-purpose data transformation: **Factory**, **Transformer**
- A general structure of ETL workflow management: **Pipeline**, **Stage**
- And other utilities to make the life easier

## Roadmap
This framework is still in development. The following APIs may evolve quite often.

- ~~Dec. 2019, open-source the framework~~
- Jan. 2020, deployment in Maven Central Repository

TBD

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




