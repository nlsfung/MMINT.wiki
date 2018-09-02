# Software Requirements
Below is a list of the prerequisites for running MMINT. Optional software are indicated as such with an explanation of the circumstances under which they are required or recommended. 

* Java 10 JDK 
* Git (Optional. For keeping MMINT up-to-date.)
* Eclipse Modeling Tools, Photon Release w/ the following extra add-ons (see the [following section](#installing-eclipse) for instructions):
    * Acceleo
    * ATL SDK (Required for class diagrams)
    * m2e - Maven Integration for Eclipse (Optional. For build automation.)
    * Papyrus for UML
    * Sirius Properties Views - Specifier Support (Optional. For using Sirius.)
    * Sirius Specifier Environment
    * Tycho Project Configurators (Optional. For build automation.)

# Installing Eclipse
The following instructions assume that Eclipse Modeling Tools (and the extra add-ons) are to be installed from scratch. If a version of Eclipse Photon already exists, then the instructions may need to be modified accordingly depending on which add-ons are missing.

1. Download installer for Eclipse Photon (http://www.eclipse.org/photon/)
1. Execute installer and choose to install Eclipse Modeling Tools.
1. Open Eclipse. For now, any directory can serve as the workspace.
1. Ensure that Eclipse is using the Java 10.
    1. Select Window > Preferences > Java > Installed JREs at the menu bar.
    1. Make sure Java 10 is listed and seleted. If not, then do so.
1. Install the additional components in Eclipse.
    1. Select Help > Install New Software
    1. Choose to work with "Photon - <http://download.eclipse.org/releases/photon>"
    1. Search for, select and install the components listed [above](#software-requirements) except Tycho Project Configurators, which is located in a different repository (see [Fig. 1.1](#fig-installing-eclipse)).
    1. Do not restart Eclipse. Instead repeat steps a-c again but:
        1. Add and use the following respository: http://repo1.maven.org/maven2/.m2e/connectors/m2eclipse-tycho/0.8.1/N/0.8.1.201704211436/
        1. Select and install Tycho Project Configurators
    1. Close or restart Eclipse to complete the installation process.

[[[https://github.com/nlsfung/MMINT/wiki/images/InstallingEclipse.png]]](https://github.com/nlsfung/MMINT/wiki/images/InstallingEclipse.png)
**<a name="fig-installing-eclipse">Fig. 1.1</a>** A screenshot of the screen for installing new software in Eclipse. In this case, the target software is Acceleo, and it has been installed already.

# Setting Up MMINT
The following instructions describe how to install MMINT and MMINT-A from source and assume familiarity with the use of [Git](https://git-scm.com/) for version control. If the latest updates of MMINT-A are not required, then it is also possible to install MMINT and MMINT-A from binary packages, the instructions for which can be found at [here](https://github.com/adisandro/MMINT/wiki/Install#binary-packages).

1. Go to a directory to contain the source files for MMINT (e.g. ~/Documents).
1. Clone one of the following Git repositories for MMINT
    * https://github.com/adisandro/MMINT.git is the official repository
    * https://github.com/nlsfung/MMINT.git contains the most recent updates for MMINT-A.
1. Check out the "develop" branch of MMINT
1. Open Eclipse. Optionally, set the cloned MMINT directory to be the workspace.
    1. Select File > Workspace > Other... and look for the MMINT directory
1. Open the Java perspective.
    1. Select Window > Perspective in the menu bar, and look for Java
1. Import the projects for MMINT into Eclipse.
    1. Select File > Import, then General > Existing Projects into Workspace
    1. Choose the cloned MMINT directory as the root directory.
    1. Under "Options", check "Search for nested projects".
    1. Select all projects starting with "edu.toronto.cs.se" to import, except (see [Fig. 1.2](#fig-setting-up)): 
        * edu.toronto.cs.se.modelepedia.z3.operator
        * edu.toronto.cs.se.modelepedia.classdiagram_mavo.operator
        * edu.toronto.cs.se.modelepedia.icse14

After refreshing, Eclipse will report 10 errors that "plugin execution [is] not covered by lifecycle configuration". These errors do not have clear, observable impact on MMINT and can therefore be ignored.

[[[https://github.com/nlsfung/MMINT/wiki/images/SettingUpMMINT.png]]](https://github.com/nlsfung/MMINT/wiki/images/SettingUpMMINT.png)
**<a name="fig-setting-up">Fig. 1.2</a>** A screenshot showing the projects to be imported. 

