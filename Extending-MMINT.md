# Adding a New Metamodel (and Basic Editor)
The following instructions describe how new metamodels (and their default editors) in Eclipse can be plugged into MMINT. These metamodels are created using [EMF](https://www.eclipse.org/modeling/emf/) <sup>[A](#usage-note-01)</sup> and comprise three projects, e.g.:
* edu.toronto.cs.se.modelepedia.classdiagram
* edu.toronto.cs.se.modelepedia.classdiagram.edit
* edu.toronto.cs.se.modelepedia.classdiagram.editor

The first project is the main one containing the Ecore specification of the model as well as the generated code. The other two projects (\*.edit and \*.editor) create an Eclipse plug-in for the metamodel, allowing it to be instantiated.

The \*.edit project need not be modified for MMINT, but to register the metamodel (the main project) with MMINT:
1. Open the plugin.xml file for the project.
1. Select the "Dependencies" tab
1. Add "edu.toronto.cs.se.mmint" as a dependency (required plug-in)
1. (Optional) Select the plugin and remove the version number from its properties
1. Select the Extensions Tab
1. Add "edu.toronto.cs.se.mmint.models" as an extension 
1. Select the added extension and expand it two levels down. (e.g. edu.toronto.cs.se.mmint.models > (modelType) > edu.toronto.cs.se.modelepedia.classdiagram.type1) 
1. Select the result (edu.toronto.cs.se.modelepedia.classdiagram.type1) to inspect its extension element details.
1. Change the name of the model type as appropriate (e.g. ClassDiagram).
1. Set the URI to be the same as that of the metamodel, which can be found by:
    1. Expand the extension "org.eclipse.emf.ecore.generated\_package"
    1. Select the result (e.g. ClassDiagramPackage).
    1. Inspect the extension element details for its URI.

# Adding a New Model Editor
*To be completed.*

# Adding a New Operator
*To be completed.*

# Using the Type MID
*To be completed*

---
<a name="usage-note-01">A</a>: A tutorial on using EMF can be found [vogella.com](http://www.vogella.com/tutorials/EclipseEMF/article.html). However, note that it is not up-to-date as the visual editor for creating EMF models are now based on Sirius instead of GMF. 

