The command-line build instructions for the OTM-DE application are relatively straightforward.  Prior to attempting a build, the following system requirements should be verified:

###System Requirements
* Java 1.7 (version 1.8 is supported, but not used for development)
* Maven 3.2.1 (version 3.3 will work, but there are some incompatibilities with Eclipse)
* Git

###Command-Line Build Instructions
If you have not already done so, clone the OTM-DE repository to your local system.  Once the codebase has been downloaded to your local system, the command-line build for the application is accomplished in two major steps:

**Step 1: Launch Eclipse P2 Repository**

_NOTE: This should only be required prior to the first command-line Maven build, or when setting the target platform in the Eclipse IDE._

1. Open a command window and navigate to the directory `<OTM-DE Root Directory>/target-definition/local-p2-site`.
2. Build and launch the local Eclipse P2 repository using the following commands:

> `$> mvn p2:site`
>
> `$> mvn jetty:run`

**Step 2: Build the Application**

1. Open a second command window and navigate to the root directory of the OTM-DE codebase.
2. Build the application using the command (omit the `skipTests` to run JUnit tests during the build):

> `$> mvn clean install -DskipTests=true`

After the build, zipped executables will be located in the directory `<OTM-DE Root Directory>/product/target/products`.