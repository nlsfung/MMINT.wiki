# Contents
* [Setting Up MMINT-A](#setting-up-mmint-a)
* [Preparing the Change Impact Assessment](#preparing-the-assessment)
* [Performing the Change Impact Assessment](#performing-the-assessment)
* [Analysing the Change Impact Results](#analysing-the-results)
* [Sample Projects](#sample-projects)

# Setting Up MMINT-A
As mentioned in the [home page](https://github.com/nlsfung/MMINT/wiki/) 
MMINT-A provides model management support for system safety assurance including 
safety case development and analysis. To achieve this, it comprises a set of 
extensions to MMINT, viz.:
* A safety case metamodel (and accompanying editor)
* Safety case slicers for propagating change impact
* A workflow for performing change impact assessment on the system models
* A safety case change impact assessment workflow that determines the potential impact of the given system changes on the associated safety case. 

The metamodel and slicers are automatically incorporated into MMINT, and therefore do not require further action from the user. However, the workflows must be manually added into MMINT, the instructions for which are as follows:
1. Convert MMINT's runtime Eclipse directory into a Git repository (using the git init command).
1. Add https://github.com/nlsfung/MMINT_Examples.git as a remote repository.
1. Pull the contents of the remote repository.
1. [Start up MMINT](https://github.com/nlsfung/MMINT/wiki/02-Using-MMINT#starting-up).
1. Import the MMINTA project.
1. [Add to the Type MID](https://github.com/nlsfung/MMINT/wiki/02-Using-MMINT#registering-new-workflows) the workflows (see [Fig. 3.1](#fig-setting-up-mminta)):
    * SliceStep_MMINTA.mid
    * Slice_MMINTA.mid
    * SafetyCaseImpact.mid.

[[[https://github.com/nlsfung/MMINT/wiki/images/SettingUpMMINTA.png]]](https://github.com/nlsfung/MMINT/wiki/images/SettingUpMMINTA.png)
**<a name="fig-setting-up-mminta">Fig. 3.1</a>** A screenshot showing the Type MID with the workflows for MMINT-A added.

# Preparing the Assessment
To apply the safety case change impact assessment workflow (SafetyCaseImpact.mid), the following inputs are required (see [Fig. 3.2](#fig-preparing-the-assessment)):
* The system models, which can include any of the following:
    * Class Diagram
    * Sequence Diagram
    * State Machine
* The system safety case
* The system megamodel, which comprises:
    * The system models
    * N-ary relations between pairs of models (i.e. N=2) detailing the dependencies between them <sup>[A](#usage-note-01)</sup>. (If model element A points to model element B, then it means B depends on A).
* The modified elements megamodel, which identify the system elements to be modified and is created as follows [using the MID editor](https://github.com/nlsfung/MMINT/wiki/02-Using-MMINT#using-the-mid-editor):
    1. Create references to the system models to be modified.
    1. Add a unary relation to each model.
    1. Use the [ModelRel editor](https://github.com/nlsfung/MMINT/wiki/02-Using-MMINT#using-the-modelrel-editor) to populate each unary relation with the modified model elements.
* The deleted elements megamodel, which identify the system elements to be deleted and is created as follows [using the MID editor](https://github.com/nlsfung/MMINT/wiki/02-Using-MMINT#using-the-mid-editor):
    1. Create references to the system models to be modified.
    1. Add a unary relation to each model.
    1. Use the [ModelRel editor](https://github.com/nlsfung/MMINT/wiki/02-Using-MMINT#using-the-modelrel-editor) to populate each unary relation with the deleted model elements.
* The safety case megamodel which contains:
    * The safety case
    * A reference to each system model
    * A 2-ary relation connecting each system model with the safety case
* The megamodel containing the four megamodels above

[[[https://github.com/nlsfung/MMINT/wiki/images/PreparingTheAssessment.png]]](https://github.com/nlsfung/MMINT/wiki/images/PreparingTheAssessment.png)
**<a name="fig-preparing-the-assessment">Fig. 3.2</a>** A screenshot showing some of the megamodels required for performing safety case change impact assessment using MMINT-A. From left to right, top to bottom, the megamodels shown are: the overall megamodel, the system megamodel, the modified elements megamodel and the safety case megamodel.

# Performing the Assessment
1. Open the megamodel containing the four megamodels.
1. Use Ctrl-Click to select, in order:
    * The system megamodel
    * The megamodel of system elements to be modified
    * The megamodel of system elements to be deleted
    * The megamodel for the safety case
1. Right-click the selection.
1. Select MMINT > Run Operator > [workflow] SafetyCaseImpact (see top of [Fig. 3.3](#fig-performing-the-assessment)).
1. Double-click the output to open the annotated safety case (see bottom of [Fig. 3.3](#fig-performing-the-assessment)).

As shown in the bottom of [Fig. 3.3](#fig-performing-the-assessment), MMINT-A distinguishes between four types of impact:
* Reuse (check mark), which indicates that the element is not impacted.
* Recheck state (circular arrow with subscript "S"), which indicates that while the element's content, while reusable, may no longer be valid.
* Recheck content (circular arrow with subscript "C"), which indicates the content of the element may require revision.
* Revise (exclamation mark), which indicates that the element's contents requires changing.

[[[https://github.com/nlsfung/MMINT/wiki/images/PerformingTheAssessment.png]]](https://github.com/nlsfung/MMINT/wiki/images/PerformingTheAssessment.png)
**<a name="fig-performing-the-assessment">Fig. 3.3</a>** A screenshot showing, at the top, the safety case change impact assessment workflow being selected for execution and, at the bottom, the resulting annotated safety case.

# Analysing the Results
Apart from the standard graphical view of safety cases, MMINT-A can also generate tables summarising (see [Fig. 3.4](#fig-analysing-the-results)):
* The amount of impact the given change has on the safety case. 
* The source of each annotation on the safety case.

For the first tabular representation (see top-right of [Fig. 3.4](#fig-analysing-the-results)), each row corresponds to a different annotation and each column a different safety case element type. Thus each cell in the table summarises the number (and percentage) of safety case elements of the corresponding type that has the corresponding annotation. For the second tabular representation (see bottom-right of [Fig. 3.4](#fig-analysing-the-results)), each row details a specific safety case element, its annotation and the source of the impact (if any).

The following instructions describe how these tables can be created:
1. Go to the Model Explorer in Eclipse, and expand the annotated safety case.
1. Right-click on "Safety Case".
1. Select the appropriate representation to create in "New Representation".
    * "new SafetyCaseRepresentation" creates another graphical view of the safety case.
    * "new SafetyCaseStatistics" creates a table summarising the number of different annotations.
    * "new SafetyCaseImpactTrace" creates a table listing the annotations and their source.

[[[https://github.com/nlsfung/MMINT/wiki/images/AnalysingTheResults.png]]](https://github.com/nlsfung/MMINT/wiki/images/AnalysingTheResults.png)
**<a name="fig-analysing-the-results">Fig. 3.4</a>** A screenshot showing, from top to bottom, left to right, the overall megamodel for performing safety case change impact assessment, a table summarising the number of different annotations, the annotated safety case, and a table summarising the source of each annotation. 

# Sample Projects
https://github.com/nlsfung/MMINT_Examples/tree/assure18 contains some sample projects for executing the safety case change impact assessment workflow. These projects, and their main models and megamodels, are as follows:

* PowerSlidingDoor (PSD), which is for assuring the safety of a sample powered sliding door system in cars.
    * **powerSD.classdiagram** The class diagram for the PSD system
    * **powerSD.safetycase** The safety case for the PSD system
    * **powerSD.sequencediagram** The sequence diagram for the PSD system
    * **PowerSDMega.mid(diag)** The PSD system megamodel
    * **PowerSDSafety.mid(diag)** The PSD safety case megamodel
    * **powerSDWorkspace.mid(diag)** The megamodel for running the workflow
    * **SliceDeleted.mid(diag)** The megamodel of deletions
    * **SliceModified.mid(diag)** The megamodel of modifications

* LaneManagementSystem (LMS), which is for assuring the safety of a sample lane management system in cars.
    * **lms_cd.classdiagram** The LMS class diagram
    * **lms_cia.mid(diag)** The megamodel for running the workflow
    * **lms_deleted.mid(diag)** The megamodel of deletions
    * **lms_mega.mid(diag)** The LMS megamodel
    * **lms_modified.mid(diag)** The megamodel of modifications
    * **lms_safety.mid(diag)** The LMS safety case megamodel
    * **lms_sc.safetycase** The LMS safety case
    * ***.sequencediagram** The sequence diagrams for four different LMS sub-systems
    * ***.statemachine** The state machines for four different LMS sub-systems

---
<a name="usage-note-01">A</a>: MMINT-A only supports binary relations that are created as n-ary relations with two connections.
