Below are the breaking changes from `v4.1.x`:

* `ExtentReports::getStartedReporters` removed
* `ExtentReports::detachReporter` removed
* `ExtentReports:setTestRunnerOutput` renamed to `addTestRunnerOutput`
* `Status::ERROR`, `Status::FATAL`, `Status::DEBUG` have been removed
* ExtentHtmlReporter removed (use ExtentSparkReporter)
* ExtentLoggerReporter removed (use ExtentSparkReporter)
* `Reporter::enableTimeline` renamed to `Reporter::setTimelineEnabled` 
