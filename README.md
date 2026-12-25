# DemoQA form automation

This Selenium and JUnit 5 test fills the DemoQA text box form in Chrome, submits it and checks the displayed values.

Use JDK 17, Maven and Chrome. The test needs network access to the practice site and may download a matching driver.

```bash
mvn test
# For a machine without a display
HEADLESS=true mvn test
```

Inspect the generated reports in target/surefire-reports/ for failures. Browser or site availability can affect results.
