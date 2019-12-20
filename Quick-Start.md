To start a project with dc-spark-framework, go and clone [this template](https://git.jcdecaux.com/qin/spark-framework-template).

Here we show a simple example of creating and saving a **Dataset[TestObject]**. The case class **TestObject** is defined as follows:

```scala
case class TestObject(partition1: Int, partition2: String, clustering1: String, value: Long)
```
## Context initialization
Suppose that we have a configuration file **local.conf** in `src/main/resources` with the following content that defines the target datastore to save our dataset:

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

```scala  
val setl: Setl = Setl.builder()
  .withDefaultConfigLoader("local.conf")
  .getOrCreate()

// Register a SparkRepository to context
setl.setSparkRepository[TestObject]("testObjectRepository")

```

## Implementation of Factory

```scala
class MyFactory() extends Factory[Dataset[TestObject]] {
  // Retrieve the active spark session
  val spark: SparkSession = SparkSession.getActiveSession.get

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
    repo.save(output)
    this
  }
  override def get(): Dataset[TestObject] = output
}
```

## Define the pipeline
We we call `setl.newPipeline()`, **Setl** will instantiate a new **Pipeline** and configure all the registered repositories as inputs of the pipeline.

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