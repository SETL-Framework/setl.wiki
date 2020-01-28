## Basic concept

With SETL, an ETL application could be represented by a `Pipeline`. A `Pipeline` contains multiple `Stages`. In each stage, we could find one or several `Factories`.

The class `Factory[T]` is an abstraction of a data transformation that will produce an object of type `T`. It has 4 methods (*read*, *process*, *write* and *get*) that should be implemented by the developer.

The class `SparkRepository[T]` is a data access layer abstraction. It could be used to read/write a `Dataset[T]` from/to a datastore. It should be defined in a configuration file. You can have as many SparkRepositories as you want.

The entry point of a SETL project is the object `com.jcdecaux.setl.Setl`, which will handle the pipeline and spark repository instantiation.


## Show me some code
You can find the following tutorial code in [the starter template of SETL](https://github.com/qxzzxq/setl-template). Go and clone it :)

Here we show a simple example of creating and saving a **Dataset[TestObject]**. The case class **TestObject** is defined as follows:

```scala
case class TestObject(partition1: Int, partition2: String, clustering1: String, value: Long)
```
### Context initialization
Suppose that we want to save our output into `src/main/resources/test_csv`. We can create a configuration file **local.conf** in `src/main/resources` with the following content that defines the target datastore to save our dataset:

```txt
testObjectRepository {
  storage = "CSV"
  path = "src/main/resources/test_csv"
  inferSchema = "true"
  delimiter = ";"
  header = "true"
  saveMode = "Append"
}
```

In our `App.scala` file, we build `Setl` and register this data store:
```scala  
val setl: Setl = Setl.builder()
  .withDefaultConfigLoader()
  .getOrCreate()

// Register a SparkRepository to context
setl.setSparkRepository[TestObject]("testObjectRepository")

```

> If your SparkSession needs further configuration, you can put all the parameters into the config path `setl.config`, for example:
> ```
> setl.config {
>   spark.app.name = "test_app"
> }
> ```

### Implementation of Factory
We will create our `Dataset[TestObject]` inside a `Factory[Dataset[TestObject]]`. A `Factory[A]` will always produce an object of type `A`, and it contains 4 abstract methods that you need to implement:
- read
- process
- write
- get

```scala
class MyFactory() extends Factory[Dataset[TestObject]] with HasSparkSession {

  // A repository is needed for writing data. It will be delivered by the pipeline
  @Delivery 
  private[this] val repo = SparkRepository[TestObject]

  private[this] var output: Dataset[TestObject] = _

  override def read(): MyFactory.this.type = {
    // we don't need to read any data
    this
  }

  override def process(): MyFactory.this.type = {
    import spark.implicits._
    output = Seq(
      TestObject(1, "a", "A", 1L),
      TestObject(2, "b", "B", 2L)
    ).toDS()
  this
  }

  override def write(): MyFactory.this.type = {
    repo.save(output)  // use the repository to save the output
    this
  }

  override def get(): Dataset[TestObject] = output

}
```

### Define the pipeline

To execute the factory, we should add it into a pipeline.

We we call `setl.newPipeline()`, **Setl** will instantiate a new **Pipeline** and configure all the registered repositories as inputs of the pipeline. Then we call `addStage` to add our factory into the pipeline.

```scala
val pipeline = setl
  .newPipeline()
  .addStage[MyFactory]()
```

### Run our pipeline
```scala
pipeline.describe().run()
```

The created dataset will be saved into `src/main/resources/test_csv`

### What's more?
As our `MyFactory` produces a `Dataset[TestObject]`, it can be used by other factories within the same pipeline.

```scala
class AnotherFactory extends Factory[String] with HasSparkSession {

  import spark.implicit._
 
  @Delivery
  val outputOfMyFactory = spark.emptyDataset[TestObject]

  override def read(): AnotherFactory.this.type = ???
  
  override def process(): AnotherFactory.this.type = ???
  
  override def write(): AnotherFactory.this.type = {
    outputOfMyFactory.show()
    this
  }
  
  override def get(): String = ???

}
```

### Generate pipeline diagram (with v0.4.1+)
You can generate a [Mermaid diagram](https://mermaid-js.github.io/mermaid/#/) by doing:
```scala
pipeline.showDiagram()
```

You will have some log like this:
```
--------- MERMAID DIAGRAM ---------
classDiagram
class MyFactory {
  <<Factory[Dataset[TestObject]]>>
  +Int
  +SparkRepository[TestObject]
}

class DatasetTestObject {
  <<Dataset[TestObject]>>
  >partition1: Int
  >partition2: String
  >clustering1: String
  >value: Long
}

DatasetTestObject <|.. MyFactory : Output
class TestObjectContainerFactory {
  <<Factory[Dataset[TestObjectContainer]]>>
  +Dataset[TestObject]
}

class DatasetTestObjectContainerFinal {
  <<Dataset[TestObjectContainer]>>
  >id: String
  >testObject: Seq[TestObject]
}

DatasetTestObjectContainerFinal <|.. TestObjectContainerFactory : Output
class IntExternal {
  <<Int>>
  
}

class SparkRepositoryTestObjectExternal {
  <<SparkRepository[TestObject]>>
  
}

TestObjectContainerFactory <|-- DatasetTestObject : Input
MyFactory <|-- IntExternal : Input
MyFactory <|-- SparkRepositoryTestObjectExternal : Input

------- END OF MERMAID CODE -------

You can copy the previous code to a markdown viewer that supports Mermaid.

Or you can try the live editor: https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiY2xhc3NEaWFncmFtXG5jbGFzcyBNeUZhY3Rvcnkge1xuICA8PEZhY3RvcnlbRGF0YXNldFtUZXN0T2JqZWN0XV0-PlxuICArSW50XG4gICtTcGFya1JlcG9zaXRvcnlbVGVzdE9iamVjdF1cbn1cblxuY2xhc3MgRGF0YXNldFRlc3RPYmplY3Qge1xuICA8PERhdGFzZXRbVGVzdE9iamVjdF0-PlxuICA-cGFydGl0aW9uMTogSW50XG4gID5wYXJ0aXRpb24yOiBTdHJpbmdcbiAgPmNsdXN0ZXJpbmcxOiBTdHJpbmdcbiAgPnZhbHVlOiBMb25nXG59XG5cbkRhdGFzZXRUZXN0T2JqZWN0IDx8Li4gTXlGYWN0b3J5IDogT3V0cHV0XG5jbGFzcyBUZXN0T2JqZWN0Q29udGFpbmVyRmFjdG9yeSB7XG4gIDw8RmFjdG9yeVtEYXRhc2V0W1Rlc3RPYmplY3RDb250YWluZXJdXT4-XG4gICtEYXRhc2V0W1Rlc3RPYmplY3RdXG59XG5cbmNsYXNzIERhdGFzZXRUZXN0T2JqZWN0Q29udGFpbmVyRmluYWwge1xuICA8PERhdGFzZXRbVGVzdE9iamVjdENvbnRhaW5lcl0-PlxuICA-aWQ6IFN0cmluZ1xuICA-dGVzdE9iamVjdDogU2VxW1Rlc3RPYmplY3RdXG59XG5cbkRhdGFzZXRUZXN0T2JqZWN0Q29udGFpbmVyRmluYWwgPHwuLiBUZXN0T2JqZWN0Q29udGFpbmVyRmFjdG9yeSA6IE91dHB1dFxuY2xhc3MgSW50RXh0ZXJuYWwge1xuICA8PEludD4-XG4gIFxufVxuXG5jbGFzcyBTcGFya1JlcG9zaXRvcnlUZXN0T2JqZWN0RXh0ZXJuYWwge1xuICA8PFNwYXJrUmVwb3NpdG9yeVtUZXN0T2JqZWN0XT4-XG4gIFxufVxuXG5UZXN0T2JqZWN0Q29udGFpbmVyRmFjdG9yeSA8fC0tIERhdGFzZXRUZXN0T2JqZWN0IDogSW5wdXRcbk15RmFjdG9yeSA8fC0tIEludEV4dGVybmFsIDogSW5wdXRcbk15RmFjdG9yeSA8fC0tIFNwYXJrUmVwb3NpdG9yeVRlc3RPYmplY3RFeHRlcm5hbCA6IElucHV0XG4iLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9fQ==

```

You can either copy the code into a Markdown viewer or just copy the link into your browser ([link](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiY2xhc3NEaWFncmFtXG5jbGFzcyBNeUZhY3Rvcnkge1xuICA8PEZhY3RvcnlbRGF0YXNldFtUZXN0T2JqZWN0XV0-PlxuICArSW50XG4gICtTcGFya1JlcG9zaXRvcnlbVGVzdE9iamVjdF1cbn1cblxuY2xhc3MgRGF0YXNldFRlc3RPYmplY3Qge1xuICA8PERhdGFzZXRbVGVzdE9iamVjdF0-PlxuICA-cGFydGl0aW9uMTogSW50XG4gID5wYXJ0aXRpb24yOiBTdHJpbmdcbiAgPmNsdXN0ZXJpbmcxOiBTdHJpbmdcbiAgPnZhbHVlOiBMb25nXG59XG5cbkRhdGFzZXRUZXN0T2JqZWN0IDx8Li4gTXlGYWN0b3J5IDogT3V0cHV0XG5jbGFzcyBUZXN0T2JqZWN0Q29udGFpbmVyRmFjdG9yeSB7XG4gIDw8RmFjdG9yeVtEYXRhc2V0W1Rlc3RPYmplY3RDb250YWluZXJdXT4-XG4gICtEYXRhc2V0W1Rlc3RPYmplY3RdXG59XG5cbmNsYXNzIERhdGFzZXRUZXN0T2JqZWN0Q29udGFpbmVyRmluYWwge1xuICA8PERhdGFzZXRbVGVzdE9iamVjdENvbnRhaW5lcl0-PlxuICA-aWQ6IFN0cmluZ1xuICA-dGVzdE9iamVjdDogU2VxW1Rlc3RPYmplY3RdXG59XG5cbkRhdGFzZXRUZXN0T2JqZWN0Q29udGFpbmVyRmluYWwgPHwuLiBUZXN0T2JqZWN0Q29udGFpbmVyRmFjdG9yeSA6IE91dHB1dFxuY2xhc3MgSW50RXh0ZXJuYWwge1xuICA8PEludD4-XG4gIFxufVxuXG5jbGFzcyBTcGFya1JlcG9zaXRvcnlUZXN0T2JqZWN0RXh0ZXJuYWwge1xuICA8PFNwYXJrUmVwb3NpdG9yeVtUZXN0T2JqZWN0XT4-XG4gIFxufVxuXG5UZXN0T2JqZWN0Q29udGFpbmVyRmFjdG9yeSA8fC0tIERhdGFzZXRUZXN0T2JqZWN0IDogSW5wdXRcbk15RmFjdG9yeSA8fC0tIEludEV4dGVybmFsIDogSW5wdXRcbk15RmFjdG9yeSA8fC0tIFNwYXJrUmVwb3NpdG9yeVRlc3RPYmplY3RFeHRlcm5hbCA6IElucHV0XG4iLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9fQ==)) 🍻  
