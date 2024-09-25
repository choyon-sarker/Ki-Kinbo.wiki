## plugins
* `id("org.jetbrains.dokka") version "1.9.20"`
## dependencies
`implementation(libs.dokka.gradle.plugin)`
## Custom output directory
* ` tasks.dokkaHtml.configure {`
*     `outputDirectory.set(file("../documentation/html"))`
* `}`
## Running Dokka
* For Windows: use `gradlew.bat`
* For Linux or Mac: use` ./gradlew`