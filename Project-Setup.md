# How to Setup a Spring Boot App with Angular Front-end
## Before starting these steps please make sure to have the following:
* IntelliJ
* GitHub
* OpenJDK 13
* Angular CLI
## Steps:
### Initial Setup
1. Open root of repo in IntelliJ
2. **Optional for multiple apps in one repo:** Add a directory named "YourAppsName" to the root of your repo
3. In IntelliJ, navigate to `File > New > Module`
4. For Module SDK, pick OpenJDK 13 that you downloaded earlier (probably located in your `Development > Java` folder
5. Pick the following for Project Metadata:
* **Group**: com.yourname OR com.companyname
* **Artifact**: appname
* **Type**: Gradle Project
* **Language**: Java or Kotlin
* **Packaging**: Jar
* **Java Version**: 13
* **Version**: 1.0.0
* **Name**: FolderName OR AppName
* **Description**: What this app is
* **Package**: This should autofill from above