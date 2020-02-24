# How to Setup a Spring Boot App with Angular Front-end
## Before starting these steps please make sure to have the following:
* IntelliJ
* GitHub
* OpenJDK 13
* Angular CLI
## Steps:
### Initial Setup
1. Open root of repo in IntelliJ
2. In IntelliJ, navigate to `File > New > Module`
3. For Module SDK, pick OpenJDK 13 that you downloaded earlier (probably located in your `Development > Java` folder
4. Pick the following for Project Metadata:
* **Group**: com.yourname OR com.companyname
* **Artifact**: appname
* **Type**: Gradle Project
* **Language**: Java or Kotlin
* **Packaging**: Jar
* **Java Version**: 13
* **Version**: 1.0.0
* **Name**: App Name
* **Description**: What this app is
* **Package**: This should autofill from above
5. For dependencies, add `Spring Web` only
6. Module name should be `AppName` with your app filled in
7. Content root should be the repo root + AppName
8. Module file location should match content root
9. Open the gitignore that is located inside your new spring boot app
10. Add `/src/main/resources/static/` to the gitignore file to avoid committing "built" web files
11. Your app should now be setup. Now on to Angular Setup 
### Angular Setup
1. Right click on your app folder and select `New > Module`
2. In the sidebar, pick `Static Web`, then `Angular CLI`
3. Click next, then enter the following paramaters:
* **Module Name**: app-name-web
* **Content Root**: repoRoot/AppName/app-name-web
* **Module File Location**: Same as content root
* **Node Interpreter and Angular CLI**: Leave as default
* Uncheck **"Use the default project setup"**
4. In the terminal, prompts will begin to show
5. For "Would you like to add Angular routing? - Enter `y`
6. For stylesheet - Select `SCSS`
7. The app will now be generated and placed in the "app-name-web" folder
8. In order to make the app build in the correct folder, open your angular.json file and change the "outputPath" to `../src/main/resources/static`
9. The above step will make it so "ng build" outputs the static web files directly into the Spring Boot "static" folder, which is served up when running the spring app
10. In a new terminal, navigate to the "app-name-web" folder and run `ng build`
### Making Your App Run
1. Right click on your app folder and select `Open Module Settings`
2. In the sidebar, click on `Project`
3. For the project SDK, choose the OpenJDK 13 from earlier
4. Open a terminal window and change into the `AppName` directory (root of Spring Boot App)
5. Setup your JAVA_HOME variable:
* **On Windows**: `set JAVA_HOME=absolute\path\to\java`
* **On Mac**: `export JAVA_HOME=absolute/path/to/java`
6. Run the Spring Boot App using the `gradlew bootRun` command
* **On Windows**: `.\gradlew bootRun`
* **On Mac**: `./gradlew bootRun`
7. Navigate to http://localhost:8080. You should see our angular app
### End of Initial Setup. Angular Project Setup to Follow