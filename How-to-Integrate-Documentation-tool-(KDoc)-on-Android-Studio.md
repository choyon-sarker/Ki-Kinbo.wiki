
[![Documentation tool integration tool tutorial here](https://drive.google.com/drive/folders/1oE_tKcrShg-UGwlN3sIpWOqgewdB6iZS)]

## plugins
* `id("org.jetbrains.dokka") version "1.9.20"`
## dependencies
`implementation(libs.dokka.gradle.plugin)`
## Custom output directory
* ` tasks.dokkaHtml.configure {`
    `outputDirectory.set(file("../documentation/html"))`
 `}`
## Running Dokka
* For Windows: use `gradlew.bat`
* Run: `gradlew.bat dokkaHtml` to generate HTML Docs
* For Linux or Mac: use` ./gradlew`
* un: `./gradlew dokkaHtml` to generate HTML Docs