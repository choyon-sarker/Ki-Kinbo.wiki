# Continuous Integration Testing: GitHub Actions

## By Yumna Tasneem

## Ocotber 2024

## 1 Introduction

### GitHub Actions can be configured to respond to any event occurring in or related

### to a repository, such as Pull Requests, the addition of a new Contributor, the

### creation of Issues, or the merging of Pull Requests.

### For instance:

- A welcome message can be automatically displayed when a new Contrib-

### utor joins.

- Upon the creation of a new Issue, a workflow can be set up to sort, label,

### assign, and execute a script to reproduce the issue.

- Full CI/CD implementations can be managed through GitHub Actions.

### A simple GitHub Actions workflow is demonstrated to run automated tests

### written in Cypress, with details and code provided in a GitHub repository.

## 2 Advantages of GitHub Actions Over JUnit

## for Continuous Integration

- Comprehensive CI/CD Integration:GitHub Actions is designed to

### automate the entire CI/CD pipeline, handling everything from building

### and testing to deployment. In contrast, JUnit5 is solely focused on unit

### testing.

- Event-Driven Workflows:GitHub Actions can trigger workflows based

### on various GitHub events (e.g., commits, pull requests, issues), allowing

### for immediate testing and deployment. JUnit5 lacks this automation for

### CI processes.

- Parallel Job Execution:GitHub Actions can run multiple jobs in par-

### allel, significantly speeding up the overall CI process, especially for larger

### Android projects with numerous tests. JUnit5 primarily runs tests se-

### quentially.

- Extensive Community Actions:The GitHub Marketplace offers a vast

### selection of reusable actions for various tasks, including deployment and

### notifications, which can be easily integrated into CI workflows. JUnit

### does not have a comparable ecosystem for automation beyond testing.

- Customizable Workflows:Users can create highly customizable work-

### flows, tailoring the CI/CD process to specific project needs without modi-

### fying the testing framework. JUnit5 focuses on testing logic and lacks this

### flexibility.

### 1


- Native GitHub Integration: Being integrated directly into GitHub,

### Actions offers seamless connectivity with repositories, pull requests, and

### issues, enhancing collaboration and visibility. JUnit5 does not provide

### direct integration with CI/CD processes.

- No Infrastructure Management: GitHub Actions runs on GitHub’s

### infrastructure, eliminating the need for managing build servers or re-

### sources. JUnit5 is a testing framework and requires an external CI system

### to run tests.

- Multi-Platform Support:GitHub Actions supports various program-

### ming languages and platforms, allowing for diverse project types beyond

### just Java/Android. JUnit5 is specialized for Java, making it less versatile

### for cross-platform projects.

## 3 Why Use GitHub Actions for Android Inte-

## gration Testing

- Automated CI/CD Pipelines
- Customizable Workflows
- Parallel Execution
- Reusable Actions
- No Infrastructure Management
- Native GitHub Integration
- Scalable and Secure

## 4 Disadvantages of GitHub Actions

### While GitHub Actions is powerful and flexible, it does have some common

### disadvantages:

- Limited Free Minutes
- Steeper Learning Curve
- Longer Build Times
- Limited Build Resources
- Debugging Complexity
- Integration with Non-GitHub Platforms

