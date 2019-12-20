# SETL

"**Data scientists' code**" is one of the most famous jokes on data scientists. As data scientists may not have a solid software engineering background, the quality of their code may vary a lot, which causes issues of reusability and maintainability in a production environment.

The initial idea of this project is to provide general coding guidelines and useful tools for all the ETL projects that use Apache Spark. We'd like to help all the data scientists and data analysts to well structure their code but with the least impact on the existing codebase. We want also to help them by removing all the non-business related code so that they can focus only on the core business logic, which is the most important part of an ETL project.

The target user groups of this framework are data analysts/scientists who work with Apache Spark, Hadoop, SQL DB, AWS, etc. I hope this framework could reduce the amount of non-business related code in your project.

In this project, the following tools are provided:
- A general Data Access Layer abstraction: **Connector**, **Repository**
- A standardized API for general-purpose data transformation: **Factory**, **Transformer**
- A general structure of ETL workflow management: **Pipeline**, **Stage**
- And other utilities to make the life easier

## Roadmap
This framework is still in development. The following APIs may evolve quite often.

TBD

## Table of contents

- [Quick start](Quick-Start)
- [Setl](Setl)
- Data Access Layer
  - [Connector](dal/Connector)
    - [FileConnector](dal/Connector#fileconnector)
    - [DBConnector](dal/Connector#dbconnector)
  - [Repository](dal/Repository)
  - [SparkRepositoryAdapter](dal/SparkRepositoryAdapter)
  - [ConnectorBuilder](dal/ConnectorBuilder)
  - [SparkRepositoryBuilder](dal/SparkRepositoryBuilder)
- Data Transformation API
  - [Transformer](trans/Transformer)
  - [Factory](trans/Factory)
- Workflow Management
  - [Stage](workflow/Stage)
  - [Pipeline](workflow/Pipeline)
  - [Pipeline execution optimization (preliminary feature)](workflow/PipelineOptimizer)
- Utilities
  - [Annotations](util/Annotations)
  - [SparkSession builder](util/SparkSessionBuilder)
  - [ConfigLoader](util/ConfigLoader)
  - [DateUtils](util/DateUtils)
  - [Condition](util/Condition)
- Developper
  - [StructAnalyser](dev/internal/StructAnalyser)
  - [SchemaConverter](dev/internal/SchemaConverter)
  - [PipelineInspector](dev/workflow/PipelineInspector)
  - [PipelineOptimizer](dev/workflow/PipelineOptimizer)
  - [DeliverableDispatcher](dev/workflow/DeliverableDispatcher)
  - [Read cache strategy](dev/internal/SparkRepository-caching)
  - [Logging](dev/internal/Logging)

## Contribution

### Developer

#### Unit test
To run unit tests



