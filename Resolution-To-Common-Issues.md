The following sections provide a number of resolutions to common problems that may be encountered during OTM-DE development:

* [Changes to the OTM-DE Compiler](#changes-to-the-otm-de-compiler)
* [Target Platform Confusion](#target-platform-confusion)

###Changes to the OTM-DE Compiler
**PROBLEM:** When changes are made in the OTM-DE-Compiler project, they are not automatically incorporated into the OTM-DE application -- even when both groups of projects are loaded into the same Eclipse workspace.

**RESOLUTION:** To incorporate compiler changes into the OTM-DE application, you must run `mvn install` on the compiler (see the [compiler's command-line build instructions](https://github.com/OpenTravel/OTM-DE-Compiler/wiki/Command-Line-Build-Instructions)).  After the compiler has been installed, you must rebuild the OTM-DE application using its [command-line build instructions](Command-Line-Build-Instructions).

###Target-Platform-Confusion




