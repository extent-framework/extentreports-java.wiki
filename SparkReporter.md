## SparkReporter

SparkReporter is one of the rich-HTML reporters available with the standard ExtentReports library. This section outlines a few unique features present.

### Anchors
An anchor will be generated for each test by default. It will appear at the right-side when you open any test, like so:

```
#test-id=2
```

![](http://extentreports.com/docs/v5/wiki/spark/anchor.png)

To navigate to the test using the anchor, simply add the uri component at the end of the report URL;

```
http://server/index.html#test-id=2
```