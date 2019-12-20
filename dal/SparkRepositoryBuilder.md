## Description

Based on the same idea of [**ConnectorBuilder**](dal/ConnectorBuilder), [**SparkRepositoryBuilder**](https://git.jcdecaux.com/DataCorp/dc-spark-sdk/blob/master/src/main/scala/com/jcdecaux/datacorp/spark/storage/SparkRepositoryBuilder.scala) helps you creating easily your **SparkRepository** :ok_hand: 

## Usage
Firstly, you should create a configuration file in your project's resources directory.

In this case, let's call it `application.conf`.

![image](uploads/3346a401cee69a022c1847634a07e1d2/image.png)

```text
csvConfiguration {
  storage = "CSV"
  path = "your/path/to/file.csv"
  inferSchema = "true"
  delimiter = ";"
  header = "true"
  saveMode = "Append"
}
```

Then you can use **ConfigLoader** to load your configuration file. By default it loads `application.conf`.
```scala
object Properties extends ConfigLoader

val repo = new SparkRepositoryBuilder[MyClass](Properties.getConfig("csvConfiguration"))
  .setSpark(sparkSession)
  .getOrCreate()

repo.findAll()
repo.save(dataset)
```

## Parameters
Please refer to [Connector documentation](dal/Connector)