The following sections provide a number of resolutions to common problems that may be encountered during OTM-DE development:

* [Changes to the OTM-DE Compiler](#changes-to-the-otm-de-compiler)
* [Target Platform Confusion](#target-platform-confusion)
* [Launcher Configuration Instructions](#launcher-configuration-instructions)

###Changes to the OTM-DE Compiler
**PROBLEM:** When changes are made in the OTM-DE-Compiler project, they are not automatically incorporated into the OTM-DE application -- even when both groups of projects are loaded into the same Eclipse workspace.

**RESOLUTION:** To incorporate compiler changes into the OTM-DE application, you must run `mvn install` on the compiler (see the [compiler's command-line build instructions](https://github.com/OpenTravel/OTM-DE-Compiler/wiki/Command-Line-Build-Instructions)).  After the compiler has been installed, you must rebuild the OTM-DE application using its [command-line build instructions](Command-Line-Build-Instructions).

###Target-Platform-Confusion
**PROBLEM:** Sometimes, Eclipse will get confused about the plugins and feature dependencies of the target platform.  When this happens, errors will pop up all over the place in the OTM-DE GUI projects.  When you open the `indigo.target` file in the `target-platform` project, you will typically see something like this:

![Broken Target Platform](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de/otmde-broken-target.png)

**RESOLUTION:** Perform the following steps to resolve this problem:

1. From a command-line window, launch the local Eclipse P2 repository as described in the [command-line build instructions](Command-Line-Build-Instructions).

1. Open the `indigo.target` file and wait for the contents of the target platform to resolve.  This may take a few minutes, but it will end with the sorts of errors shown in the screen shot above.

1. Select all of the location URL's displayed in the target platform editor and click the `Update` button.  It will usually take a few minutes to refresh the contents from each repository.  When the update is finished, the editor should look like the screen shot displayed below.

1. Click the `Set as Target Platform` link and wait for the background tasks to complete.  At the end of this process, the compilation errors should disappear from the other GUI projects.

1. Close the `indigo.target` file WITHOUT SAVING!

![Resolved Target Platform](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de/otmde-resolved-target.png)

###Launcher Configuration Instructions
At times, OTM-DE developers may need to update the configurations used to launch the application or test suites from within the Eclipse environment.  The following steps provide instructions for adjusting these launch configurations:

1. Open Launcher Configuration (`Run -> Run Configurations...`)
1. Select the Launch Configuration you want to edit
1. Check the top-level `Workspace` checkbox and uncheck `Target Platform`
1. Click the `Add Required Plug-Ins` button
1. If any of the `Workspace` plug-ins are unselected, check them manually
1. Uncheck the following Workspace plug-ins (NON-TEST LAUNCHERS ONLY):
    * `org.opentravel.schemas.stl2Developer.reposvc`
    * `org.opentravel.schemas.stl2Developer.test`
    * `org.opentravel.schemas.stl2Developer.test.ui` _(only needed for UI tests)_
    * `org.opentravel.schemas.stl2Developer.test.utils`
1. If the 'schema-compiler' project is checked under the 'Workspace' section, uncheck it (this is from the OTM-DE-Compiler project, and should not be included in the RCP configuration).
1. Ensure the following plug-ins from the target platform are selected:
    * `org.apache.aries.spifly.dynamic.bundle`
    * `org.apache.aries.org.apache.aries.spifly.core-internal`
    * `org.apache.aries.org.apache.aries.spifly.weaver-internal`
    * `org.apache.aries.util`
    * `org.apache.commons.codec`
    * `org.apache.felix.gogo.command`
    * `org.apache.felix.gogo.runtime`
    * `org.apache.felix.gogo.shell`
    * `org.eclipse.draw2d`
    * `org.eclipse.equinox.console`
    * `org.eclipse.gef`
    * `org.objectweb.asm`
    * `org.objectweb.asm.all.debug`
    * `org.objectweb.asm.tree`
1. Click the 'Validate Plug-Ins' button to ensure that no unresolved dependencies remain
1. Click the 'Apply' button
