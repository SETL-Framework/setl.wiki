You can find the code of this tuturial in [the starter template of SETL](https://github.com/qxzzxq/setl-template). Go and clone it :)

Here we show a simple example of creating and saving a **Dataset[TestObject]**. The case class **TestObject** is defined as follows:

```scala
case class TestObject(partition1: Int, partition2: String, clustering1: String, value: Long)
```
## Context initialization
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

In our `App.scala` file, we register this data store:
```scala  
val setl: Setl = Setl.builder()
  .withDefaultConfigLoader("local.conf")
  .getOrCreate()

// Register a SparkRepository to context
setl.setSparkRepository[TestObject]("testObjectRepository")

```

## Implementation of Factory
We will create our `Dataset[TestObject]` inside a `Factory[Dataset[TestObject]]`. A `Factory[A]` will always produce an object of type `A`, and it contains 4 abstract methods that you need to implement:
- read
- process
- write
- get

```scala
class MyFactory() extends Factory[Dataset[TestObject]] with HasSparkSession {

  // A repository is needed for writing data. 
  // It will be delivered by the pipeline
  @Delivery 
  var repo: SparkRepository[TestObject] = _  
  var output: Dataset[TestObject] = _

  override def read(): MyFactory.this.type = this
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

## Define the pipeline

To execute the factory, we should add it into a pipeline.

We we call `setl.newPipeline()`, **Setl** will instantiate a new **Pipeline** and configure all the registered repositories as inputs of the pipeline. Then we call `addStage` to add our factory into the pipeline.

```scala
val pipeline = setl
  .newPipeline()
  .addStage[MyFactory]()
```

## Run our pipeline
```scala
pipeline.describe().run()
```

The created dataset will be saved into `src/main/resources/test_csv`