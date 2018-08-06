# Setting Up MMINT-A
MMINT-A comprises a set of extensions to MMINT, viz.:
* A safety case metamodel (and accompanying editor)
* Safety case slicers for propagating change impact
* A workflow for performing change impact assessment on the system models
* The complete safety case change impact assessment workflow

The metamodel and slicers are automatically incorporated into MMINT, and thus do not require further action from the user. However, the workflows must still be incorporated into MMINT, the instructions for which are as follows:
1. Go to https://github.com/nlsfung/MMINT_Examples/tree/assure18 
1. Download the MMINTA directory into MMINT's runtime Eclipse directory.
1. [Start up MMINT](https://github.com/nlsfung/MMINT/wiki/Using-MMINT#starting-up).
1. Import the MMINTA project.
1. [Add to the Type MID](https://github.com/nlsfung/MMINT/wiki/Using-MMINT#registering-new-workflows) the workflows:
    * SliceStep_MMINTA.mid
    * Slice_MMINTA.mid
    * SafetyCaseImpact.mid.

# Preparing the Assessment
To apply the safety case change impact assessment workflow (SafetyCaseImpact.mid), the following inputs are required:
* The system models, which can be one of the following:
    * Class Diagram
    * Sequence Diagram
    * State Machine
* The system safety case
* The system megamodel, which comprises:
    * The system models
    * 2-ary relations between pairs of models <sup>[A](#usage-note-01)</sup>
* The megamodel of system elements to be modified, created by [using the MID editor](https://github.com/nlsfung/MMINT/wiki/Using-MMINT#using-the-mid-editor) to:
    1. Create references to the system models to be modified.
    1. Add a unary relation to each model to specify the model elements to be modified.
* The megamodel of system elements to be deleted, created by following the instructions above.
* The megamodel for the safety case containing:
    * The safety case
    * A reference to each system model
    * A 2-ary relation connecting each system model with the safety case
* The megamodel containing the four megamodels above

# Performing the Assessment
1. Open the megamodel containing the four megamodels.
1. Use Ctrl-Click to select, in order:
    * The system megamodel
    * The megamodel of system elements to be modified
    * The megamodel of system elements to be deleted
    * The megamodel for the safety case
1. Right-click the selection.
1. Select MMINT > Run Operator > [workflow] SafetyCaseImpact…
1. Double-click the output to open the annotated safety case.

# Analysing the Results
Apart from the standard graphical view of safety cases, MMINT-A can also generate tables summarising:
* The amount of impact the given change has on the safety case. 
* The source of each annotation on the safety case.

The following instructions describe how these tables can be created:
1. Go to the Model Explorer in Eclipse, and expand the annotated safety case.
1. Right-click on “Safety Case”.
1. Select the appropriate representation to create in “New Representation”.
    * “new SafetyCaseRepresentation” creates another graphical view of the safety case.
    * “new SafetyCaseStatistics” creates a table summarising the number of different annotations.
    * “new SafetyCaseImpactTrace” creates a table listing the annotations and their source.

---
<a name="usage-note-01">A</a>: MMINT-A only supports binary relations that are created as n-ary relations with two connections.