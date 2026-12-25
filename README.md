# DemoQA text box test

I used Selenium and JUnit 5 to fill in the [DemoQA form](https://demoqa.com/text-box) and check the submitted values. The test scrolls to the submit button, waits for the result and checks the name, email and both addresses.

With Chrome, JDK 17 and Maven installed, run `mvn test`. For a headless run, use `HEADLESS=true mvn test`.

The test opens the live practice site, so it needs an internet connection. Maven writes failure details to `target/surefire-reports/`.
