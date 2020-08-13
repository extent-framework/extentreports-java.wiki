ExtentReports can be used with classic Java setup, just like any standard Java library.  Although you can copy the ExtentReports jars, the recommended way is to use dependency management tools such as Maven or Gradle (below). The only requirement is you need Java SDK `v1.8` or higher. Before you begin, you should check the version of installed JDK using the following command:

```
$ java -version
```

Note: The package `com.relevantcodes` was used upto version 2. `com.aventstack` is the package for Versions 3+.

* [search.maven.org](https://search.maven.org/artifact/com.aventstack/extentreports)
* [mvnrepository.com](https://mvnrepository.com/artifact/com.aventstack/extentreports)

### Maven

```xml
<dependency>
  <groupId>com.aventstack</groupId>
  <artifactId>extentreports</artifactId>
  <version>${version}</version>
</dependency>
```

### Gradle

```
dependencies {
  compile "com.aventstack:extentreports:${version}"
}
```