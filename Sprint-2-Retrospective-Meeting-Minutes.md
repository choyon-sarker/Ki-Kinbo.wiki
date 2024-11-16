## Date, Time and Platform
`November 16, 2024` `10.00 AM` `Discord`

## Attendees
`Lamia Binta Latif (LB)`
`Choyon Sarker (CS)`
`Raian Rashid (RR)`
`Yumna Tasneem (YT)`
`Nuzhat Nairy Afrin (NN)`

## Meeting Chair
`Choyon Sarker (CS)`
## Note - taker
`Lamia Binta Latif (LB)`

## Sprint 2 Retrospective Insights and Evaluation
* What went well ?
* What went wrong ?
* Opportunities for Improvement
* Takeaways from this Sprint

## Insights and Evaluation
### Lamia Binta Latif (LB)
1. **What Went Well**   
I Successfully specified and created test cases for “Place Order” feature. developed the front end for the 'Cancel Order' module, implementing all necessary functions in alignment with TDD. I generated and executed comprehensive test cases, ensuring thorough coverage.
In sprint 2, I applied the MVVM architecture with a deeper understanding than in sprint 1, achieving a more precise separation of concerns across the model, view, and viewmodel components. I adhered to coding standards at each step and successfully generated documentation using KDoc.

1. **What Went Wrong**   
I attempted to connect to the database and retrieve data but was unsuccessful. To work around this, I created a mock database and used it for my test cases. However, I encountered issues with the test environment—it crashed, and I was unable to re-establish it for testing my functions. Additionally, I faced a GitHub error when trying to push my changes to the 'CancelOrder_LB' branch, which prevented me from updating the branch with my latest code so I Have to create a new branch ‘cancelOrderFinal_LB’. As a team, we also struggled with implementing continuous integration, which remains incomplete.

1. **Opportunities for Improvement** 
* **Database Connectivity:** Improve methods for reliable database access to enable real-world testing without relying on mock data.
* **Test Environment Stability:** Enhance the resilience of the test environment, and update the gradle version.
* **GitHub Issue Resolution:** Strengthen version control practices by troubleshooting GitHub errors and setting up backup branches to avoid delays.
* **Continuous Integration (CI):** Focus on completing CI to streamline testing and deployment, improving team workflow and integration consistency.
              
### Choyon Sarker (CS)
1. **What Went Well**   
I successfully specified and created test cases for the 'Place Order' feature according to Test-Driven Development (TDD). I developed the front-end for this module, ensuring all necessary functions were implemented in line with TDD principles. Additionally, I applied the MVVM architectural pattern in a more structured manner than in sprint 1, maintaining coding standards throughout. I created a Git branch named 'PlaceOrder_CS,' pushed every minor change to this branch, and generated documentation using KDoc and Dokka.Successfully created and executed  CI (Continuous Integration ) environment for main git branch.

1. **What Went Wrong**   
During the middle of the sprint work in Android Studio, my test environment crashed due to incompatible Gradle builds. I identified the problem when I tried to apply CI in our project. As a result, merge conflicts occurred for all branches whenever I pulled and pushed through the CI pipeline.

1. **Opportunities for Improvement**   
* **Android Studio Test Environment :** I need to gain a clearer understanding of using the Android Studio test environment and Gradle builds. Unnecessary Gradle build issues can crash the entire environment.
* **Continuous Integration (CI) and  GitHub Actions :** I also need a deeper understanding of Continuous Integration (CI), specifically how to apply CI through GitHub Actions, as well as how to handle pull and push requests and merge branches using CI.

### Raian Rashid (RR)
1. **What Went Well**.   
Successfully created Pay Bill functionality and generated several test cases for the TDD approach. Layout created, and everything was pushed to the git branch.
1. **What Went Wrong**.  
Several merge conflicts faced during the CI process. More options of payment methods were missing.

1. **Opportunities for Improvement**.   
Different payment options can be implemented. For a better CI approach, new code updates should be pushed to the main branch as well to reduce and fix merge conflicts.

### Yumna Tasneem (YT)
1. **What Went Well**   
Designed UI for track order functionality and generated possible test cases for every feature.   Everything related to this functionality was pushed in the respective github branch.

1. **What Went Wrong**   
Test case failures were faced in the process. Merge conflicts faced in the CI process. 

1. **Opportunities for Improvement**  
More features can be added in the testing and for CI implementation, new code updates  to be pushed in the main branch to reduce merge conflicts.

### Nuzhat Nairy Afrin(NN)
1. **What Went Well**   
I successfully implemented the 'Track Stock Levels' module.
I followed coding standards consistently and utilized KDoc to generate detailed documentation, improving the maintainability and clarity of the codebase.
I created and executed multiple test cases using hardcoded and dummy data, ensuring robust functionality, adhering to TDD (Test-Driven Development) principles. This approach helped identify potential issues early in the development cycle.
In Sprint 2, I applied the MVVM architecture more effectively, I had made a mistake on Sprint 1, which I resolved with the help of my teammates, achieving a better separation of concerns between the model, view, and viewmodel components.

1. **What Went Wrong**   
While attempting to set up the testing environment, I faced multiple issues, which occurred due to my limitation of knowledge, It resulted in a significant delay.
I used dummy datas which were hardcoded for test cases, but this limited real-world accuracy.
Additionally, the test environment was unstable. The Android Studio Gradle had some bugs which they said would fix on their upgraded version. As a result, frequent crashes slowed progress and made testing more challenging.
On GitHub, I faced problems pushing my changes to the 'TrackStockLevels_NN' branch, as the remote branch contained work that I didn’t have locally. I had to forcely push my current work to my Github branch.
Furthermore, our team struggled to implement Continuous Integration (CI), leaving automated testing and deployment incomplete.

1. **Opportunities for Improvement**  
* **Database Connectivity:** Prioritize resolving database issues by experimenting with alternative connectivity methods or using a more stable database solution for smoother integration and testing.
* **Test Environment Resilience:** Focus on making the test environment more robust, including reviewing dependencies, upgrading the Gradle version, and allocating time for infrastructure stability.
* **GitHub Workflow Efficiency:** Improve version control practices by regularly synchronizing local and remote branches, and establish guidelines for managing merges and conflicts.
* **Continuous Integration (CI):** Allocate team resources to complete the CI pipeline, automating testing and deployment to save time and enhance collaboration.


## Takeaways from this Sprint
* Improve database access methods for real-world testing, reducing reliance on mock data. Enhance database connectivity and resolve Android Studio test environment issues, particularly Gradle compatibility, to prevent crashes and ensure stability.

* Complete the CI pipeline using GitHub Actions for automated testing, builds, and deployments. Finalize CI setup to ensure consistent, automated testing and deployment, reducing manual errors.

* Expand test coverage with real data to improve testing accuracy beyond mock data limitations. Integrate real-world data into tests to enhance accuracy, coverage, and reliability.

* Strengthen version control by managing backup branches and regular merging to minimize conflicts. Improve GitHub workflow by addressing push/pull errors, setting up backup branches, and establishing routine merging to avoid conflicts and ensure synchronization.

* Apply MVVM with a clear separation of concerns and continue using KDoc for clean, maintainable documentation. Maintain the MVVM structure and enhance documentation practices to ensure clarity and long-term code maintainability.

* Improve team familiarity with CI setup and test environment management. Foster knowledge sharing and upskilling to ensure the team manages CI and test environments effectively.

* Automate testing, builds, and deployments through CI to increase efficiency and reduce manual errors. Prioritize automation in testing, builds, and deployments to streamline processes and improve overall project efficiency.


