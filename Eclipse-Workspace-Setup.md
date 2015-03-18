Follow these steps to setup the OTM-DE projects in your Eclipse workspace:

###Import Maven Projects Into Eclipse

1. If you have not already done so, perform the tasks described in these sections:
    1. [Eclipse Installation](https://github.com/OpenTravel/OTM-DE-Compiler/wiki/Eclipse-Installation) _(links to OTM-DE-Compiler project)_
    1. [Command-Line Build Instructions](Command-Line-Build-Instructions)

1. Open your Eclipse workbench and select `File -> Import...` from the main menu.

1. Select `Existing Maven Projects` from the list and click `Next`.

1. Select the root directory of the OTM-DE codebase that you cloned from GitHub.  Then confirm the import of all projects that are displayed in the dialog.
![Confirm import of Maven projects](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de/import-otmde-1.png)

1. When prompted, confirm the setup of Maven plugin connectors.
![Confirm setup of Maven plugin connectors](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de/import-otmde-2.png)

1. Confirm the installation of new components when prompted by clicking `Next -> Next -> Accept License Agreement -> Finish`.
![Confirm installation of new components](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de/import-otmde-3.png)

1. Confirm Eclipse restart when prompted.

###Post-Import Actions
After the Maven projects have been successfully imported, there will be A LOT of errors.  This is because the target platform (currently Eclipse Indigo) has not yet been assigned.  Perform the following steps to configure your target platform:

1. From the command-line, you will need to launch a local Eclipse P2 repository.  This process is described in the [Command-Line Build Instructions](Command-Line-Build-Instructions).

1. In Eclipse, open the "indigo.target" file in the "target-definition" project.

1. Wait for the "Resolving Target Definition" background task to finish running.  This may take several minutes, but you will see a list of sub-items appear under each location URL when this is done.
![Resolved Targets for OTM-DE](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de/otmde-resolved-target.png)

1. Click the "Set as Target Platform" link.

1. Close the "indigo.target" file.  If prompted to save, choose to close without saving!
