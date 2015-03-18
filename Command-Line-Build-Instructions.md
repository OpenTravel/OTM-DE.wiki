The command-line build instructions for the OTM-DE application are relatively straightforward.  Prior to attempting a build, the following system requirements should be verified:

###System Requirements
* Java 1.6 or 1.7 (version 1.8 is not yet supported)
* Maven 3.0.5 (later versions of Maven not yet supported)
* Git

###Command-Line Build Instructions
If you have not already done so, clone the OTM-DE-Compiler repository to your local system.  Once the codebase has been downloaded to your local system, the command-line build for the application is accomplished in two major steps:

1. Open a command window and navigate to the directory `<OTM-DE Root Directory>/target-definition/local-p2-site`.
2. Build and launch the local Eclipse P2 repository using the following commands:

> `$> mvn p2:site`
>
> `$> mvn jetty:run`

1. Open a second command window and navigate to the root directory of the OTM-DE codebase.
2. Build the application using the command:

> `$> mvn clean install -DskipTests=true`

After the build, zipped executables will be located in the directory `<OTM-DE Root Directory>/product/target/products`.