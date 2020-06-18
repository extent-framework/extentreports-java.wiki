You can apply custom configuration to each reporter using XML, JSON or Java. 

### Java

```java
spark.config(
  ExtentSparkReporterConfig.builder()
    .theme(Theme.DARK)
    .documentTitle("MyReport")
    .build()
);

// or:

ExtentSparkReporter spark = new ExtentSparkReporter("spark.html");
spark.config().setTheme(Theme.DARK);
spark.config().setDocumentTitle("MyReport");
```

### XML

[View spark-config.xml](https://github.com/extent-framework/extentreports-java/tree/master/config)

```java
final File CONF = new File("config/spark-config.xml");
ExtentSparkReporter spark = new ExtentSparkReporter("target/spark/spark.html");
spark.loadXMLConfig(CONF);
```

### JSON

Version 4 and earlier had the ability to consume configuration-XML files, a functionality that remained unchanged in v5.0. External configuration can now be loaded via JSON also, as demonstrated below:

[View spark-config.json](https://github.com/extent-framework/extentreports-java/tree/master/config)

```java
final File CONF = new File("config/spark-config.json");
ExtentSparkReporter spark = new ExtentSparkReporter("target/spark/spark.html");
spark.loadJSONConfig(CONF);
```