Welcome to the pa-iscde-dacgo wiki!

This repository provides the Outline Component, 2 Plug-In projects for the OutlineComponent:
* one that integrates the CodeGenerator component,
* and another that alters the view area. 

It also has the required components to operate the OutlineComponent as it was intended.
One of the plug-in projects uses services from the CodeGenerator component.

There's also a listener for a UML service, when you click on a UML box that represents a class, the OutlineComponent will analyze and display that class.

***

If you want to develop a plug-in component for the Outline, all you have to do is create an extension to the "pa.iscde.outline.actions" extension point, and create a class that implements the interface OutlineAction.

# OutlineAction
If you implement this interface you'll have to implement one method:

> run(Composite area, String filePath,List<String> selectedAttributes,List<String> selectedMethods,List<String> selectedElements, List<OutlineElement> allElements);

If you create an OutlineAction extension, the OutlineView will create a clickable button that will run what you implement.
You are given:
* @param area, represents the outline components base composite.
* @param filePath, is the currently selected file that is open in java editor.
* @param selectedAttributes, is a list that contains all selected attributes in the outline tree, they are strings that take the form "VarType varName".
* @param selectedMethods, is a list that contains all selected methods in the outline tree, they are strings that take the form "ReturnType methodName(paramType1, paramType2)".
* @param selectedElements, is a list that contains all selected elements in the outline tree.
* @param allElements, is a list of OutlineElement that contains all elements in the outline tree.

# OutlineElement
An outline element reprents a root node on the outline tree, this means it is either a class, an interface, or an enum.
The implementation of this model can be found under "outline.extensibility.models".


***

# CustomImageMap

You are also given the opportunity to costumize the look of the outline view, all the icon you see in the outline view can be modified.
All you need to do is extend the "pa.iscde.outline.imagemap" extension point, and extend the CustomImageMap class by passing an object of type Map<String,Image> to the super constructor.

Be sure to follow the naming conventions for your image files, or your icons won't show up!

## Naming Convention for Icon Filenames
### TYPE:
 * enum.png
 * interface.png
 * class.png
 * no_type.png

 ### MODIFIERS:
 * abstract.png
 * static.png
 * final.png
 * static_final.png
 * constructor.png
 * no_modifier.png
 
 ### ATTRIBUTES/METHODS:
 * attribute_private.png
 * attribute_protected.png
 * attribute_public.png
 
 * method_private.png
 * method_protected.png
 * method_public.png
 
 ### OTHERS:
 * outline.png - Sets the outline window icon.
 * package.png
 * packge_empty.png
 * default.png - Image used when type was not treated properly or found.