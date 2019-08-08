# Contents
* [Starting Up](#starting-up)
* [Configuring MMINT](#configuring-mmint)
* [Inspecting the Type MID](#inspecting-the-type-mid)
* [Inspecting an Operator](#inspecting-an-operator)
* [Inspecting a Workflow](#inspecting-a-workflow)
* [Creating a New Project](#creating-a-new-project)
* [Creating a Megamodel](#creating-a-megamodel)
* [Using the MID Editor](#using-the-mid-editor)
* [Using the ModelRel Editor](#using-the-modelrel-editor)
* [Creating a Workflow](#creating-a-workflow)
* [Using the Workflow Editor](#using-the-workflow-editor)
* [Registering New Workflows](#registering-new-workflows)

# Starting Up
1. Run Eclipse. If necessary, switch to the workspace containing the MMINT source files.
1. Right-click on any MMINT project (e.g. the first one, edu.toronto.cs.se.mavo)
1. Select Debug As > Eclipse Application (see [Fig. 2.1](#fig-starting-up)). If this option is not available, try another project.

Once these steps are completed, MMINT will launch as a new instance of Eclipse. By default, the workspace for MMINT is named "runtime-EclipseApplication" and is located under the same parent directory as the original workspace.

[[[https://github.com/nlsfung/MMINT/wiki/images/StartingUpMMINT.png]]](https://github.com/nlsfung/MMINT/wiki/images/StartingUpMMINT.png)
**<a name="fig-starting-up">Fig. 2.1</a>** A screenshot showing the final step in starting a new Eclipse application.

# Configuring MMINT
The following are the main configuration options are available in MMINT, which can be enabled or disabled by opening up the MMINT menu in the menu bar and selecting or deselecting them (see [Fig. 2.2](#fig-configuring-mmint)).

* **Show labels on ModelRel links** Enables labels on newly-created binary links in a model relationship (see [ModelRel Editor](#using-the-modelrel-editor))
* **Show labels on ModelRel endpoints** Enables labels on the endpoints of newly-created n-ary relationships in a MID (see [MID Editor](#using-the-mid-editor)) or in a ModelRel (see [ModelRel Editor](#using-the-modelrel-editor))
* **Trace Operator execution** Keeps track of any operators used to create models in the MID. It is recommended that this option be enabled as it is required for some operators (e.g. workflows). 
* **Delete Models from file system** Enables automatic deletion of models from the file system whenever they are deleted from a megamodel (i.e. an instance MID). Since this deletion is irreversible, it is recommendeded that this option be disabled.

[[[https://github.com/nlsfung/MMINT/wiki/images/ConfiguringMMINT.png]]](https://github.com/nlsfung/MMINT/wiki/images/ConfiguringMMINT.png)
**<a name="fig-configuring-mmint">Fig. 2.2</a>** A screenshot showing the menu for configuring MMINT.

# Inspecting the Type MID
The Type MID is a mega-metamodel showing all the model types, relation types and operators that have been incorporated into and can be used in MMINT. To inspect it, select MMINT > Open Type MID from the menu bar (see [Fig. 2.3](#fig-inspecting-the-type-mid)). Double-click on the elements of the Type MID to inspect its implementation details or, if an error occurs (due to the operating system), determine the filename and location in which it is implemented (see [Fig. 2.4](#fig-inspecting-an-operator)). 

[[[https://github.com/nlsfung/MMINT/wiki/images/InspectingTheTypeMid.png]]](https://github.com/nlsfung/MMINT/wiki/images/InspectingTheTypeMid.png)
**<a name="fig-inspecting-the-type-mid">Fig. 2.3</a>** A screenshot showing the Type MID and the menu item for opening it.

[[[https://github.com/nlsfung/MMINT/wiki/images/InspectingAnOperator.png]]](https://github.com/nlsfung/MMINT/wiki/images/InspectingAnOperator.png)
**<a name="fig-inspecting-an-operator">Fig. 2.4</a>** A screenshot showing the implementation location of the ModelRelPropagation operator.

# Inspecting an Operator
To determine which operator can be applied to a selection of model and model relations, MMINT relies on not only the contents of the selection but also the order in which the contents were selected. In order words, the model operators for a class diagram and a sequence diagram - selected in that order - may be different from those for a sequence diagram and a class diagram. To check the order of the inputs of an operator:

1. Find the project in which the model operator is implemented (e.g. edu.toronto.cs.se.mmint.operator).
1. Open its "plugin.xml" file and select the "plugin.xml" tab.
1. Search for the extension with the operator type name set as that of the desired model operator (e.g. "ModelRelPropagation").
1. Iterate through the elements in the "inputs" of the extension to determine the order of the operator inputs (see [Fig. 2.5](#fig-inspecting-the-operator-inputs)).
    1. The name of the parameter type (e.g. "original") is used in the source code to extract the parameter from the other inputs.
    1. The type of the parameter can be determined by checking the source code or its target type URI.

[[[https://github.com/nlsfung/MMINT/wiki/images/InspectingTheOperatorInputs.png]]](https://github.com/nlsfung/MMINT/wiki/images/InspectingTheOperatorInputs.png)
**<a name="fig-inspecting-the-operator-inputs">Fig. 2.5</a>** A screenshot of the plugin.xml file with details of the inputs to the ModelRelPropagation operator. This operator accepts two inputs, original and trace, both of which are model relations.

# Inspecting a Workflow
To determine the order of the inputs of a workflow (see [Fig. 2.6](#fig-inspecting-the-workflow-inputs)):
1. Open the workflow's .mid and .middiag files.
1. Determine the inputs of the workflow by searching the .middiag file for all boxes with no arrows pointing towards them.
    1. The yellow ones represent input models (or megamodels).
    1. The grey ones represent input model relations.
1. Determine the order of the inputs by checking the list of models in the .mid file.

[[[https://github.com/nlsfung/MMINT/wiki/images/InspectingTheWorkflowInputs.png]]](https://github.com/nlsfung/MMINT/wiki/images/InspectingTheWorkflowInputs.png)
**<a name="fig-inspecting-the-workflow-inputs">Fig. 2.6</a>** A screenshot of .mid and .middiag files for the SafetyCaseImpact workflow. This operator accepts four inputs (in this specific order): SysMega, SysMod, SysDel and SafetyMega.

# Creating a New Project
1. Select File > New > Project > Sirius > Modeling Project (see [Fig. 2.7](#fig-creating-a-new-project)).
1. Give the project a name (e.g. HelloWorld) and choose a location for the project if desired.

[[[https://github.com/nlsfung/MMINT/wiki/images/CreatingANewProject.png]]](https://github.com/nlsfung/MMINT/wiki/images/CreatingANewProject.png)
**<a name="fig-creating-a-new-project">Fig. 2.7</a>** A screenshot showing the type of projects to create for MMINT.

# Creating a Megamodel
The following instructions describe how to create megamodels in MMINT. Note that megamodels are also referred to as **instance MID**s (Model Interconnection Diagrams) in MMINT, but to clearly distinguish between instance MIDs for megamodels and workflow MIDs for workflows, this manual will mainly use the terms "megamodel" (and "workflow") instead.

1. Right-click on a project (e.g. HelloWorld).
1. Select New > Other, and search for Instance MID (see [Fig. 2.8](#fig-creating-a-megamodel)).
1. Choose the appropriate parent directory and file name for the MID diagram (e.g. HelloMegamodel.middiag).<sup>[A](#usage-note-01)</sup> Click "Next" to continue. 
1. Choose the appropriate parent directory and file name for the MID domain model underlying the MID diagram (e.g. HelloMegamodel.mid).<sup>[B](#usage-note-02)</sup> Click "Finish" to create new, empty megamodel.
1. Use the [MID Editor](#using-the-mid-editor) to populate the megamodel.

[[[https://github.com/nlsfung/MMINT/wiki/images/CreatingAMegamodel.png]]](https://github.com/nlsfung/MMINT/wiki/images/CreatingAMegamodel.png)
**<a name="fig-creating-a-megamodel">Fig. 2.8</a>** A screenshot showing the creation of an instance MID (i.e. a megamodel).

# Using the MID Editor
To create a new model using the MID editor:
1. Select "New Model" on the palette and click on an empty space in the MID.
1. Search for the desired model and editor (e.g. ClassDiagram representation).
1. Follow the instructions specific to the selected model and editor. E.g. for Sirius:
    1. Give the model an appropriate name (e.g. HelloClassDiagram).
    1. Choose the root of the meta-model (e.g. Class Diagram) as the model object.

To import an existing model into a MID:
1. Select "Import Model" on the palette and click on an empty space in the MID.
1. Search for and select the desired model to import. 

To create a reference to a model in a different MID:
1. Right-click the MID and select "Create Shortcut…"
1. Search for and select the model to reference to.

To create a new binary model relation inside a MID:
1. Select "New Binary Rel" on the palette.
1. Click and hold on the source model of the relation.
1. Drag a connection to the target model of the relation.
1. Use the [ModelRel editor](#using-the-modelrel-editor) to edit which specific model elements are related.

To create a new n-ary model relation inside a MID:
1. Select "New Nary Rel" on the palette and click on the MID.
1. Choose "ModelRel" as the model relationship type, and give it a name.
1. Select "Connect Model".
1. Click on the model relation and drag to (one of) the model or model references to be related.
1. Repeat until all appropriate models and references are connected by the model relation.
1. Use the [ModelRel editor](#using-the-modelrel-editor) to edit which specific model elements are related.

To operate on a collection of models inside a MID:
1. Select in the appropriate order <sup>[C](#usage-note-03)</sup> all models and relations required as inputs to the operator (using Ctrl-Click).
1. Right-click and select the desired operator under MMINT > Run Operator (see [Fig. 2.9](#fig-using-the-mid-editor)). For higher-order operators, further operators must be selected as input.

[[[https://github.com/nlsfung/MMINT/wiki/images/UsingTheMidEditor.png]]](https://github.com/nlsfung/MMINT/wiki/images/UsingTheMidEditor.png)
**<a name="fig-using-the-mid-editor">Fig. 2.9</a>** A screenshot showing a megamodel and a list of actions that can be performed on the selected "powerSD_CD" class diagram.

# Using the ModelRel Editor
The ModelRel editor shows which model elements are related to each other in a model relation. In a newly created model relation, no elements are related to each other, thus the editor would display a collection of empty yellow boxes, one for each model connected by the relation. The following instructions describe how these boxes can be populated with model elements that can then be related together (see [Fig. 2.10](#fig-using-the-modelrel-editor)).

1. Double-click on a model relation to open the editor.
1. Open the "Outline" view in Eclipse if not open already.
    1. Select on the menu bar Window > Show View > Other...
    1. Look for and select the Outline view.
1. Add model elements to the relation.
    1. Find the desired model element in the Outline view.
    1. Click and drag the desired model element from the Outline view onto the appropriate yellow box.
1. Connect the model elements together as appropriate.
    *  For a binary mapping between model elements:
        1. Select "New Binary Mapping" in the palette.
        1. Drag from one model element to the other. <sup>[D](#usage-note-04)</sup>
    * For an n-ary mapping:
        1. Select "New Nary Mapping" in the palette and click on an empty space.
        1. Give the mapping an optional name.
        1. Select "Connect Model Element" in the palette.
        1. Drag from the mapping to the appropriate model element.
        1. Repeat the previous two steps as appropriate.

[[[https://github.com/nlsfung/MMINT/wiki/images/UsingTheModelRelEditor.png]]](https://github.com/nlsfung/MMINT/wiki/images/UsingTheModelRelEditor.png)
**<a name="fig-using-the-modelrel-editor">Fig. 2.10</a>** A screenshot showing the ModelRel editor. The bottom left shows the Outline view which can be used to populate the yellow boxes with model elements. In this case, all model elements are related to each other by binary mappings.

# Creating a Workflow
1. Right-click on a project (e.g. HelloWorld).
1. Select New > Other, and search for the Workflow MID (see [Fig. 2.11](#fig-creating-a-workflow)).
1. Choose the appropriate parent directory and file name for the MID diagram (e.g. sayHello.middiag). Click "Next" to continue. 
1. Choose the appropriate parent directory and file name for the MID domain model underlying the MID diagram (e.g. sayHello.mid). Click "Finish" to create new, empty workflow.
1. Use the [Workflow Editor](#using-the-workflow-editor) to populate the workflow.

[[[https://github.com/nlsfung/MMINT/wiki/images/CreatingAWorkflow.png]]](https://github.com/nlsfung/MMINT/wiki/images/CreatingAWorkflow.png)
**<a name="fig-creating-a-workflow">Fig. 2.11</a>** A screenshot showing the wizard for creating a workflow MID (as opposed to an instance MID).

# Using the Workflow Editor
Workflows are visualised in the same manner as megamodels, but the models in workflows represent the types of input, output and intermediary models that are instantiated when the workflow is executed. To create a new workflow:

1. Add a new input model to the workflow.
    1. Click on "New Model" on the palette and then on an empty area of the workflow.
    1. Select the desired model type.
1. Repeat the first step until all input models are added. The order the input models are added to the workflow determines the order in which the models must be selected to be operated on.
1. Follow the steps of operating on megamodels (see [Using the MID Editor](#using-the-mid-editor)) to add the appropriate operators to the worklow (see [Fig. 2.12](#fig-using-the-workflow-editor)). Repeating this process creates a series of operator applications starting with the input models and ending with the output models.

[[[https://github.com/nlsfung/MMINT/wiki/images/UsingTheWorkflowEditor.png]]](https://github.com/nlsfung/MMINT/wiki/images/UsingTheWorkflowEditor.png)
**<a name="fig-using-the-workflow-editor">Fig. 2.12</a>** A screenshot showing the workflow editor. In this case, the workflow accepts two MIDs and two MIDRels as inputs, and a new model operator is being added to w3.

# Registering New Workflows
Before they can be used like other operators, newly created workflows must be registered in MMINT by following the instructions below:
1. Open the [Type MID](#inspecting-the-type-mid).
1. Click on "New Operator Type" in the palette and select an empty spot in the Type MID.
1. Look for and select the workflow to add to the MID (see [Fig. 2.13](#fig-registering-new-workflows)).
1. Change the name of the workflow if desired.

[[[https://github.com/nlsfung/MMINT/wiki/images/RegisteringNewWorkflows.png]]](https://github.com/nlsfung/MMINT/wiki/images/RegisteringNewWorkflows.png)
**<a name="fig-registering-new-workflows">Fig. 2.13</a>** A screenshot showing the window for adding new workflow operators to the Type MID.

---
<a name="usage-note-01">A</a>: The MID diagram is the graphical visualisation of a megamodel, which is built on top of the [Graphical Modeling Framework (GMF)](http://www.eclipse.org/modeling/gmp) in Eclipse. 

<a name="usage-note-02">B</a>: The MID domain model is the actual instance of a megamodel, which is built on top of the [Eclipse Modeling Framework (EMF)](http://www.eclipse.org/modeling/emf). 

<a name="usage-note-03">C</a>: The order in which the models and relations are selected must be the same as the order specified for the operator.

<a name="usage-note-04">D</a>: Binary mappings are directional in MMINT.

