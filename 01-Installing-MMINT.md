# Software Requirements
Below is a list of the prerequisites for running MMINT. Optional software are indicated as such with an explanation of the circumstances under which they are required or recommended. For this wiki, it is assumed that all prerequisites are installed. 

* Java 12 JDK 
* Git (Optional. For keeping MMINT up-to-date.)
* Eclipse Modeling Tools, 2019-06 Release with the following add-ons (see the [following section](#installing-eclipse) for instructions):
    * Acceleo
    * ATL SDK (Required for class diagrams)
    * Papyrus for UML
    * Sirius Properties Views - Specifier Support (Optional. For using Sirius.)
    * Sirius Specifier Environment

# Installing Eclipse
The following instructions assume that Eclipse Modeling Tools (and the extra add-ons) are to be installed from scratch. If the required version of Eclipse already exists, then the instructions may need to be modified accordingly depending on which add-ons are missing.

1. Download [Eclipse Modeling Tools](https://www.eclipse.org/downloads/packages/release/2019-06/r).
1. Move the files to the desired location and set up shortcuts to the executable (e.g. eclipse.exe) if so desired.
1. Open Eclipse. For now, any directory can serve as the workspace, which is the default location where all files are saved.
1. Ensure that Eclipse is using the Java 12.
    1. Select Window > Preferences > Java > Installed JREs at the menu bar.
    1. Make sure Java 12 is listed and seleted. If not, then do so.
      1. Click "Add..", select "Standard VM" and click "Next".
      1. Click "Directory" and search for the home directory of Java 12 (e.g. C:\Program Files\Java\jdk-12).
      1. Click finish and check the added Java JDK to make it the default (see [Fig. 1.1](#fig-configuring-java)).
1. Install the additional components in Eclipse.
    1. Select Help > Install New Software
    1. Choose to work with "2019-06 - <http://download.eclipse.org/releases/2019-06>"
    1. Search for, select and install the components listed [above](#software-requirements) (see [Fig. 1.2](#fig-installing-eclipse)).
    1. Close or restart Eclipse to complete the installation process.

[[[https://github.com/nlsfung/MMINT/wiki/images/SettingTheDefaultJDK.png]]](https://github.com/nlsfung/MMINT/wiki/images/SettingTheDefaultJDK.png)
**<a name="fig-configuring-java">Fig. 1.1</a>** A screenshot showing Java 12 being set to default.

[[[https://github.com/nlsfung/MMINT/wiki/images/InstallingEclipse.png]]](https://github.com/nlsfung/MMINT/wiki/images/InstallingEclipse.png)
**<a name="fig-installing-eclipse">Fig. 1.2</a>** A screenshot of the screen for installing new software in Eclipse. In this case, the target software is Acceleo.

# Setting Up MMINT
The following instructions describe how to install MMINT and MMINT-A from source and assume familiarity with the use of [Git](https://git-scm.com/) for version control. Furthermore, it assumes that the user will be adding his or her own extensions to MMINT. If neither user extensions nor the latest updates of MMINT-A are required, then it is also possible to install MMINT and MMINT-A from binary packages, the instructions for which can be found at [here](https://github.com/adisandro/MMINT/wiki/Install#binary-packages).

1. Create a fork of the official GitHub repository for MMINT (https://github.com/adisandro/MMINT.git).
1. Decide on a directory in the computer to store the source files for MMINT (e.g. ~/Documents).
1. Clone the forked GitHub repository. This will create a new directory for MMINT (e.g. ~/Documents/MMINT).
1. Check out the "develop" branch of MMINT. 
1. Add https://github.com/adisandro/MMINT.git as a remote repository (e.g. git remote add upstream https://github.com/adisandro/MMINT.git). This allows updates to be pulled from the main "develop" branch of the official repository.
1. Add https://github.com/nlsfung/MMINT.git as a remote repository (e.g. git remote add upstream-mminta https://github.com/nlsfung/MMINT.git) to retrieve the latest updates for MMINT-A.
1. Pull the latest updates for MMINT-A from the remote "develop" branch if desired (e.g. git pull upstream-mminta develop).
1. Open Eclipse. Optionally, set the cloned MMINT directory to be the default workspace.
    1. Select File > Workspace > Other... and look for the MMINT directory
1. Import the projects for MMINT (and MMINT-A) into Eclipse.
    1. Select File > Import, then General > Existing Projects into Workspace
    1. Choose the cloned MMINT directory (e.g. ~/Documents/MMINT) as the root directory.
    1. Under "Options", check "Search for nested projects".
    1. Select all projects starting with "edu.toronto.cs.se" to import, except (see [Fig. 1.3](#fig-setting-up)): 
        * edu.toronto.cs.se.modelepedia.z3.operator
        * edu.toronto.cs.se.modelepedia.classdiagram_mavo.operator
        * edu.toronto.cs.se.modelepedia.icse14

[[[https://github.com/nlsfung/MMINT/wiki/images/SettingUpMMINT.png]]](https://github.com/nlsfung/MMINT/wiki/images/SettingUpMMINT.png)
**<a name="fig-setting-up">Fig. 1.3</a>** A screenshot showing the projects to be imported. 

