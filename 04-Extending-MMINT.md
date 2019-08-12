# Contents
* [Adding a New Metamodel (and Basic Editor)](#adding-a-new-metamodel-and-basic-editor)
* [Adding a New Sirius Editor](#adding-a-new-sirius-editor)
* [Adding a New Operator](#adding-a-new-operator)

# Adding a New Metamodel (and Basic Editor)
The following instructions describe how new metamodels (and their default editors) in Eclipse can be plugged into MMINT. These metamodels are created using [EMF](https://www.eclipse.org/modeling/emf/) and generally comprise three projects<sup>[A](#usage-note-01)</sup>, e.g.:
* edu.toronto.cs.se.modelepedia.classdiagram
* edu.toronto.cs.se.modelepedia.classdiagram.edit
* edu.toronto.cs.se.modelepedia.classdiagram.editor

The first project is the main one containing the Ecore specification of the model as well as the generated code. The other two projects (\*.edit and \*.editor) create an Eclipse plug-in for the metamodel, allowing it to be instantiated and edited (in a tree representation).

The \*.edit project need not be modified for MMINT, but to register the metamodel (the main project) with MMINT (see [Fig. 4.1](#fig-adding-a-new-metamodel)):
1. Open the plugin.xml file for the project.
1. Select the "Dependencies" tab
1. Add "edu.toronto.cs.se.mmint" as a dependency (required plug-in)
1. (Optional) Select the plugin and remove the version number from its properties
1. Select the "Extensions" tab
1. Add "edu.toronto.cs.se.mmint.models" as an extension 
1. Select the added extension and expand it two levels down. (e.g. edu.toronto.cs.se.mmint.models > (modelType) > edu.toronto.cs.se.modelepedia.classdiagram.type1) 
1. Select the result (edu.toronto.cs.se.modelepedia.classdiagram.type1) to inspect its extension element details.
1. Change the name of the model type as appropriate (e.g. ClassDiagram).
1. Set the URI to be the same as that of the metamodel, which can be found by:
    1. Expand the extension "org.eclipse.emf.ecore.generated_package"
    1. Select the result (e.g. ClassDiagramPackage).
    1. Inspect its extension element details for its URI. (e.g. http://se.cs.toronto.edu/modelepedia/ClassDiagram)


[[[https://github.com/nlsfung/MMINT/wiki/images/AddingANewMetamodel.png]]](https://github.com/nlsfung/MMINT/wiki/images/AddingANewMetamodel.png)
**<a name="fig-adding-a-new-metamodel">Fig. 4.1</a>** A screenshot showing the extension element details for registering a class diagram metamodel with MMINT.

To register the \*.editor project with MMINT:
1. Open the plugin.xml file for the project.
1. Select the "Dependencies" tab
1. Add "edu.toronto.cs.se.mmint" as a dependency (required plug-in)
1. (Optional) Select the plugin and remove the version number from its properties
1. Select the "Extensions" tab
1. Add "edu.toronto.cs.se.mmint.editors" as an extension 
1. Select the added extension and expand it one level down. (e.g. edu.toronto.cs.se.mmint.editors > edu.toronto.cs.se.modelepedia.classdiagram.editor.editorType1 (editorType))
1. Select the result (edu.toronto.cs.se.modelepedia.classdiagram.editor.editorType1) to inspect the extension element details of the editor type. 
1. Set the modelTypeUri to be the same as the metamodel URI. (e.g. http://se.cs.toronto.edu/modelepedia/ClassDiagram)
1. Set the id to be the same as the editor ID, which can be found by:
    1. Expand the extension "org.eclipse.ui.editors".
    1. Select the result (e.g. ClassDiagram Model Editor)
    1. Inspect its extension element details for its id (e.g. edu.toronto.cs.se.modelepedia.classdiagram.presentation.ClassDiagramEditorID)
1. Set the wizardId to be the same as the wizard ID of the editor, which can be found by:
    1. Expand the extension "org.eclipse.ui.newWizards".
    1. Select the second result (e.g. ClassDiagram Model (wizard))
    1. Inspect its extension element details for its id (e.g. edu.toronto.cs.se.modelepedia.classdiagram.presentation.ClassDiagramModelWizardID)
1. Expand the added extension ("edu.toronto.cs.se.mmint.editors") one further level down. (e.g. to edu.toronto.cs.se.modelepedia.classdiagram.editor.type1)
1. Select the result to inpect the extension element details of the editor.
1. Give the editor an arbitrary name (e.g. ClassDiagram tree)
1. Give the editor a unique URI (e.g. http://se.cs.toronto.edu/modelepedia/Tree_ClassDiagram)

# Adding a New Sirius Editor
The following instructions describe how new model editors created using [Sirius](https://www.eclipse.org/sirius/) <sup>[B](#usage-note-02)</sup> can be plugged into MMINT. Sirius is the main framework for creating graphical editors in Eclipse Photon, and each of these editors typically comprise a single project, e.g.:
* edu.toronto.cs.se.modelepedia.classdiagram.design

To register the .design project with MMINT:
1. Open the plugin.xml file for the project.
1. Select the "Dependencies" tab
1. Add "edu.toronto.cs.se.mmint" as a dependency (required plug-in)
1. (Optional) Select the plugin and remove the version number from its properties
1. Select the "Extensions" tab
1. Add "edu.toronto.cs.se.mmint.editors" as an extension 
1. Select the added extension and expand it one level down. (e.g. edu.toronto.cs.se.mmint.editors > edu.toronto.cs.se.modelepedia.classdiagram.editor.editorType1 (editorType))
1. Select the result (edu.toronto.cs.se.modelepedia.classdiagram.editor.editorType1) to inspect the extension element details of the editor type (see top of [Fig. 4.2](#fig-adding-a-new-sirius-editor)). 
1. Set the modelTypeUri to be the same as the metamodel URI. (e.g. http://se.cs.toronto.edu/modelepedia/ClassDiagram)
1. Give the editor type an arbitrary ID (e.g. edu.toronto.cs.se.modelepedia.classdiagram.design)
1. Set isDiagram to true.
1. Set the wizardId to be the same as the wizard ID of the default editor, which can be found by:
    1. Expand the extension "org.eclipse.ui.newWizards".
    1. Select the second result (e.g. ClassDiagram Model (wizard))
    1. Inspect its extension element details for its id (e.g. edu.toronto.cs.se.modelepedia.classdiagram.presentation.ClassDiagramModelWizardID)
1. Expand the added extension ("edu.toronto.cs.se.mmint.editors") one further level down. (e.g. to edu.toronto.cs.se.modelepedia.classdiagram.editor.type1)
1. Select the result to inpect the extension element details of the editor (see bottom of [Fig. 4.2](#fig-adding-a-new-sirius-editor)).
1. Give the editor an arbitrary name (e.g. ClassDiagram representation)
1. Give the editor a unique URI (e.g. http://se.cs.toronto.edu/modelepedia/Representation_ClassDiagram)

[[[https://github.com/nlsfung/MMINT/wiki/images/AddingANewSiriusEditor.png]]](https://github.com/nlsfung/MMINT/wiki/images/AddingANewSiriusEditor.png)
**<a name="fig-adding-a-new-sirius-editor">Fig. 4.2</a>** A screenshot showing the extension element details for registering a Sirius editor (for class diagrams) with MMINT.

# Adding a New Operator
The following instructions describe how to register a new model operator with MMINT.<sup>[C](#usage-note-03)</sup>
1. Open the plugin.xml file for the operator's project (e.g. edu.toronto.cs.se.modelepedia.classdiagram.operator).
1. Select the "Dependencies" tab
1. Make sure "edu.toronto.cs.se.mmint" is added as a dependency (required plug-in)
1. Make sure "edu.toronto.cs.se.mmint.operator" is added as a dependency (required plug-in)
1. Select the "Extensions" tab
1. Add "edu.toronto.cs.se.mmint.operators" as an extension 
1. Select the added extension and expand it two levels down. (e.g. edu.toronto.cs.se.mmint.operators > (operatorType) > edu.toronto.cs.se.modelepedia.classdiagram.operator.type1 (type))
1. Select the result to inspect the extension element details of the editor type (see [Fig. 4.3](#fig-adding-a-new-operator)). 
1. Give the operator type an arbitrary name. (e.g. Slice)
1. Give the operator type a unique uri. (e.g. http://se.cs.toronto.edu/modelepedia/Operator_CDSlice)
1. Search for and specify the class implementing the operator (e.g. edu.toronto.cs.se.modelepedia.classdiagram.operator.CDSlice)
1. Specify the supertype of the operator (if any) by:
    1. Right-click the extension element (edu.toronto.cs.se.modelepedia.classdiagram.operator.type1)
    1. Select New > superType.
    1. Set its URI to be the same as the URI of the supertype's URI (e.g. http://se.cs.toronto.edu/mmint/Operator_Slice)
1. Right-click on "(operatorType)" and select New > inputs.
1. Register each input to the operator (in order) by:
    1. Right-click on "(inputs)" and select New > parameter
    1. Expand "(parameter)" one level down.
    1. Inspect the extension element details of the parameter type (e.g. edu.toronto.cs.se.modelepedia.classdiagram.operator.type1)
    1. Give the parameter type an arbitrary name (e.g. criterion)
    1. Give the parameter type a unique URI (e.g. http://se.cs.toronto.edu/modelepedia/Operator_CDSlice-CDRel/criterion)
    1. Specify the supertype of the parameter type (if any) by following analogous instructions as before.
    1. Inspect the extension element details of the parameter type end point (e.g. edu.toronto.cs.se.modelepedia.classdiagram.operator.typeEndpoint1)
    1. Set its targetTypeUri to be the URI of the target type of the parameter (e.g. http://se.cs.toronto.edu/modelepedia/CDRel) 
1. Register each output from the operator (in order) by following analogous instructions for the previous step. 

Once MMINT is restarted, any new metamodels and operators that were added will appear in the [Type MID](https://github.com/nlsfung/MMINT/wiki/02-Using-MMINT#inspecting-the-type-mid) and be available for use in the instance and workflow MIDs.

[[[https://github.com/nlsfung/MMINT/wiki/images/AddingANewOperator.png]]](https://github.com/nlsfung/MMINT/wiki/images/AddingANewOperator.png)
**<a name="fig-adding-a-new-operator">Fig. 4.3</a>** A screenshot showing the addition of a "Slice" operation in MMINT.

---
<a name="usage-note-01">A</a>: A tutorial on using EMF can be found on [vogella.com](http://www.vogella.com/tutorials/EclipseEMF/article.html). However, note that it is not up-to-date as the visual editor for creating EMF models are now based on Sirius instead of GMF. 

<a name="usage-note-02">B</a>: A tutorial on using Sirius can be found on [eclipse.org](http://www.eclipse.org/sirius/getstarted.html). 

<a name="usage-note-03">C</a>: The details of the MMINT API for implementing model operators are beyond the scope of this manual.
