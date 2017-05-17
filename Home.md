Android Development Acceleration Library Edit should help and accelerate the development of and Android Application.

The project organization and its features will be described here.

# Project structure

* **[[location]]** 
* **[[account]]**  
* **[[bus]]**  
* **[[adapter]]**  
* **[[fragment]]**  
* **[[network]]**  
* **[[util]]**
* **[[manager]]**  

# Configuring file header

You must **[[Configure file header]]** file header in Android Studio to make new files automatically have the header file.

# Deploy & Distribution

ADAL are available in [bintray](https://bintray.com/massivedisaster/maven).

To deploy and distribute the artifacts in jcenter you need to do the follow steps:

* 1º Edit (increment) the value of the variable **libraryVersionName** in the **build.gradle** of the project.
* 2º Execute the script **./maven-deploy.sh "username" "password"**.

# Adding a new Module

To add a new module to the ADAL you need to do the follow steps:

* 1º When you add a new module to the project you need to add to the dependencies of the module **ADAL** in **build.gradle**.

* 2º Then you need to add the module name to the array available on the script **maven-deploy.sh**.




