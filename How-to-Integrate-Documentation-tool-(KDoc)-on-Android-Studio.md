## Watch on Our Youtube Channel
[Documentation tool integration tutorial on Youtube](https://youtu.be/lcpnnJtDdAU?si=Zzrk5WZtCTo8pbpB)
## Watch on Our Google Drive Link
[Documentation tool integration tool tutorial here](https://drive.google.com/file/d/15T3oQ9LTJNigVFTcd7SepFdtzkQJrjvR/view?usp=sharing)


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