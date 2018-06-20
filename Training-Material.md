**Get an overview of the tool with the following [slides](http://angel539.github.io/extremo/slides/article.pdf).**

***

Extremo is an open source tool that provides assistance during the modelling process. It offers an extensible approach to extract information from a set of technical spaces. This heterogeneous information is stored in a common data model, so that it can be queried and visualized in a uniform way.

This training teaches how to use the assistant in your modelling project. Specifically, this training teaches:

* How to install the assistant setting up the required software and configure the IDE.
* How to create a new Extremo project and presentation of the tool.
* How to import resources into the assistant.
* How to query the imported resources.
* How to integrate the gathered information into a model under-construction.

## Installation

You can download the tool following the instructions you will find in the [Installation](https://github.com/angel539/extremo/wiki/Installation) section. Then, this tutorial is designed for the Eclipse Modelling Framework (EMF) users that pretend to receive assistance reusing existing knowledge in a variety of information sources. To use this tutorial you do not need a specific level of expertise, but it is supposed you have experience in meta-modelling with EMF and the modelling techniques in order to understand the context of the tool.

## Presentation of the tool
### Creating a new Extremo project

You can create a new Extremo project by choosing the main menu "File -> New -> Project". Select a "New Extremo Project" from the "Extremo" category and continue clicking on "Next" until the end.

![User-Guide-2](http://angel539.github.io/extremo/images/user-guide/2.png)

After that, you can invoke the "Extremo" perspective in order to show the views that goes with the plugin. This action can be done clicking in the "Open perspective" option (label 1) and opening the "Extremo" perspective (label 2).

![User-Guide-1](http://angel539.github.io/extremo/images/user-guide/1.png)

### Presentation of the views

The Extremo perspective shows the Project Navigator (label 1) along with the repository view (label 2), the search results view and the constraint evaluation view (label 3), and the options to import new resources and search entities that are charged in the repository (label 4).

![User-Guide-3](http://angel539.github.io/extremo/images/user-guide/3.png)

## Importing resources

Next, we show how to import new resources into the common data model. The Import Resource Wizard Dialog can be invoked by clicking in ![Importing Resources](http://angel539.github.io/extremo/images/package.gif). First, you must select the Extremo Project you are working with, next give a 'Name' and a 'Description' to the repository. Finally, select the local folder where the local resources are located.

![User-Guide-4](http://angel539.github.io/extremo/images/user-guide/4.png)

Next, select the list of resources to import. If in the same case of Ecore and XMI the schemas and the descriptions are in different files you can choose all of them here and in the next screen select which resource acts as descriptor.

![User-Guide-5](http://angel539.github.io/extremo/images/user-guide/5.png)

Finally, select the resource that acts as schema / descriptor. For example, in the case of Ecore / XMI, the Ecore file acts as descriptor of the rest of the files (label 1). The list of resources has an assistant associated by its extension. If the assistant has not been selected, please select one (label 2). If, all the resources are descriptors then you can avoid this step and continue clicking on 'Finish'.

![User-Guide-6](http://angel539.github.io/extremo/images/user-guide/6.png)

## Querying

Next figure shows the Eclipse IDE with the Extremo perspective open, which includes the imported resource collection in the repository view (label 1). The meta-model construction phase involved the use of some queries in order to explore the entities saved in the repository. We have provided a catalogue based on accepted quality criteria in conceptual modelling. To open the Query Wizard Dialog click on the ![Querying](http://angel539.github.io/extremo/images/queries.png) icon (label 2).

![User-Guide-7](http://angel539.github.io/extremo/images/user-guide/7.png)

The next figure shows the query dialog by which any of the defined queries can be selected (label 1), input values can be given to each of its input parameters, and services can be selected depending on the types of the parameters (label 2).

![User-Guide-13](http://angel539.github.io/extremo/images/user-guide/13.png)

Some of the queries have parameters based on Primitive Types and others have parameters based on types from the model repository. For example in the query called "A Semantic Node is type of" the user must select the element from the model repository where a semantic node acts as type (descriptor) of a set of descriptions.

![User-Guide-12](http://angel539.github.io/extremo/images/user-guide/12.png)

Finally, next figure shows the set of resources in the repository view and a set of search results shown in the search view.

![User-Guide-14](http://angel539.github.io/extremo/images/user-guide/14.png)

### List of queries

The full list of queries implemented with the tool are:

* **A NamedElement has a name**: Checks if a NamedElement object has a name that matches with a value. Options: name: PrimitiveTypeParam typed as string.
* **All instances of a NamedElement**: Returns all the NamedElements that are instances of another one. Options: type: ModelTypeParam and recursive: PrimitiveTypeParam typed as boolean.
* **A node with a property with value X**: Checks if a SemanticNode object has a data property which has a concrete value. Options: value: PrimitiveTypeParam typed as string.
* **A node has more than a number of parents**: Checks if a SemanticNode object has more than a number of supers instances. Options: parents: PrimitiveTypeParam typed as int.
* **A node has more than a number of children**: Checks if a SemanticNode object has more than a number of subs instances. Options: children: PrimitiveTypeParam typed as int.
* **Attributes are overloaded**: Checks if a SemanticNode object contains more than a number of DataProperties. Options: maxattrs: PrimitiveTypeParam typed as int.
* **References are overloaded**: Checks if a n: SemanticNode object contains more than a number of ObjectProperties. Options: maxrefs: PrimitiveTypeParam typed as int.
* **An abstract node without children**: Checks if a SemanticNode object is abstract and there are no supers instances.
* **An abstract node with an unique child**: Checks if a SemanticNode object is abstract and it has only a supers instance.
* **Data Properties Value**: Checks if a DataProperty object has a concrete value. Options: valuefield: PrimitiveTypeParam typed as string.
* **Nodes without descriptions**: For a resource, split the nodes in two groups. The first one refers to the nodes with descriptions are the second one refers to the nodes without descriptions. Options: resource: ModelTypeParam typed as Resource.
* **Isolated nodes**: Checks if a resource contains nodes that are isolated. Options: resource: ModelTypeParam typed as Resource.
* **A hierarchy is too deep**: Checks if a node is too deep on a level of hierarchy. Options: maxdepth: PrimitiveTypeParam typed as int.
* **No node is referred from too many others**: In a resource, checks if there is a node that is referred from too many others. Options: maxrefs: PrimitiveTypeParam typed as int and resource: ModelTypeParam typed as Resource.
* **Hierarchy Splitter**: For a resource, split the nodes in groups. In every group a inheritance hierarchy is left. Options: resource: ModelTypeParam typed as Resource.

## Integration with a modelling tool and model traversals

The idea of Extremo is to be a modelling assistant easy to integrate in other (meta-)modelling tools. Hence, we have assessed to what extent this integration is feasible, by integrating Extremo with a set of tools developed by third-parties. In some cases, the original code was not accessible, while in others it was. In the first case, we used the UML model editor, the standard Ecore editor and Exeed, an enhanced version of the built-in EMF reflective tree-based editor that enables developers to customize the labels and icons of model elements. All these solutions are based on a TreeEditor, an extensible part of the Eclipse infraestructure.

Then, in upper part of the next figure, there are a set of the action contributions to the pop-up contextual menu. The action contributions provide the mapping between our common data model and the intrinsic model of the TreeEditor. In the lower part of the figure, a set of model traversal operations can be found in order to navigate though the elements. Extremo traversal-functionalities include options such as Reveal On Repository (to reveal the repository that contains the search result), Go To Type (for an element description), and Go To Domain (for an object property).

![User-Guide-8](http://angel539.github.io/extremo/images/user-guide/8.png)

Next figure shows how this is achieved in practice. The repository view of Extremo is shown in the lower part. In this view, the user can select a number of elements that are to be incorporated into the Ecore model editor shown in the upper part. Clicking on the "Create Ecore Structure" action contribution a set of elements from the repository will be added to the meta-model under contruction. Finally, the Ecore editor in the figure shows already the Ecore elements added from the assistant.

![User-Guide-9](http://angel539.github.io/extremo/images/user-guide/9.png)

### Resource Explorer

Next figure shows the resource explorer. In particular, it shows an instance of our common data model and the relationships between nodes. Since the resource explorer is based on a component for graph-based visualization, the SemanticNode instances are represented as nodes and the ObjectProperty instances are represented as edges of the graph.

![User-Guide-11](http://angel539.github.io/extremo/images/user-guide/11.png)

The resource explorer can be invoked from every resource with an action contribution to the pop-up contextual menu of the repository view.

![User-Guide-10](http://angel539.github.io/extremo/images/user-guide/10.png)