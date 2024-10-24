Junit 5 Integration Testing Tool

          Lamia Binta Latif
              ID: 366

Introduction
This document explores how JUnit 5 can be used for integration testing in the Ki-Kinbo!! .Integration testing ensures that various modules of the application (e.g., UI components, ViewModels, APIs, and database interactions) work together seamlessly. JUnit 5 provides a modern testing framework with powerful features, such as parameterized tests, assertions, dependency injections, and extensions that allow us to implement integration tests effectively.

Why Use JUnit 5 for Ki-Kinbo!!
JUnit 5 is suitable for Ki-Kinbo!! because it offers:
* Modular Architecture: Allows us to run different components in isolation or together.
* Mocking Capabilities: Works well with Mockito to simulate APIs, databases, or other services.
* Compatibility with Kotlin: Supports Kotlin syntax and features, ensuring smooth integration.
* CI/CD Integration: Plays well with Gradle or Maven builds, which is crucial for automated testing pipelines.

## Setting Up JUnit 5 for the Ki-Kinbo!! Project
Step 1: Add Dependencies in build.gradle
Add the following dependencies to the project’s build.gradle file:
Code:
dependencies {
    // JUnit 5 Core
    testImplementation "org.junit.jupiter:junit-jupiter:5.8.2"

    // Mockito for Mocking
    testImplementation "org.mockito:mockito-core:4.0.0"

    // Robolectric for Android Component Testing
    testImplementation "org.robolectric:robolectric:4.8"

    // Espresso for UI Testing (if needed)
    androidTestImplementation "androidx.test.espresso:espresso-core:3.5.1"

    // Android Test Runner
    androidTestImplementation "androidx.test:runner:1.5.2"
}


## 1. JUnit 5
JUnit 5 is a testing framework. It helps in writing and organizing tests, such as unit tests or integration tests, and running them locally or in a CI environment.
Pros of JUnit 5 for Android Integration Testing:
* Flexible Testing Framework: Supports unit, integration, and parameterized tests.
* Kotlin-friendly: Works well with Kotlin coroutines and DSL.
* Mocking Support: Can be combined with tools like Mockito for more advanced integration testing.
* Local & Instrumentation Tests: Works locally or with Android Instrumented Tests (Espresso, etc.).
* IDE Integration: Easily run tests inside Android Studio.
## Cons:
Not automated unless integrated with a CI/CD pipeline.
Requires setting up mocks or a test environment manually.



## 2. GitHub Actions
GitHub Actions is a continuous integration/continuous deployment (CI/CD) tool. It automates workflows like building, testing, and deploying code every time you push changes to your repository.
Pros of GitHub Actions for Android Integration Testing:
* Automation of Testing: You can run JUnit tests automatically on every push or pull request.
* Parallel Execution: Supports running tests on different Android versions/emulators.
* CI/CD Friendly: Automates build, test, and deploy workflows.
* Integration with GitHub: Provides status checks for pull requests to ensure that tests pass before merging.
* Pre-built Android Runners: GitHub Actions provides Android-specific actions, making it easy to set up workflows.
## Cons:
Requires YAML configuration, which can have a learning curve.
Slower feedback loop compared to running JUnit tests locally (since it depends on network and cloud speed).

Which One Should You Use?
Both JUnit 5 and GitHub Actions serve distinct roles in testing your Android app:
* JUnit 5: Use it to write and run your integration tests locally or in development.
* GitHub Actions: Use it to automate your integration tests every time you push code, ensuring consistency across builds and pull requests.

## Recommended Approach
Combine both: Write your tests using JUnit 5 and run them automatically using GitHub Actions.
JUnit 5 ensures that your integration tests are robust.
GitHub Actions ensures that your tests run consistently across different environments, preventing regressions and ensuring code quality.
Example Workflow Using Both:
Write integration tests using JUnit 5.
Configure GitHub Actions to:
Build your project.
Run the JUnit 5 tests on multiple Android emulator versions (e.g., API 21, 29, 33).
Monitor results directly from GitHub's UI and enforce checks on pull requests.
In conclusion, both tools are complementary, and using them together offers the best results for reliable integration testing. JUnit 5 handles the test logic, and GitHub Actions automates running those tests across environments, ensuring code quality throughout development.

## Note: After all the discussion we can choose Junit5 for unit testing which will work perfectly in local machine and Github action for integration testing which automates integration testing.
