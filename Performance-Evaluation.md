### **Settings**

In order to provide an evaluation about the performance of the tool, we generated 2 sets of 12 models using a [random instantiator](https://github.com/atlanmod/mondo-atlzoo-benchmark/tree/master/fr.inria.atlanmod.instantiator) with 10 to 50000 objects respectively. The models were generated according to two metamodels.

Model Set #1: Persons. These models contain elements of two types (Male and Female) with two attributes: [name: String, age: int].

Model Set #2: Petri Nets. These models contain nodes (Node) of two types interrelated with arcs of two types (Arcs).

The first set, according to a metamodel without relations between the elements. That means, isolated entities.
The second set, according to a metamodel with entities related between them. 

We imported the 12 models, originally in XMI format to our common data model and we checked that all the imported models maintain all the information from the original sources.

***

### **Experiment 1 and 2**: Data Injection and Predicate-based queries (with and w/o services)

**Video Demo** showing a moment during the execution of the experiment:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/B8dwMoS2na0/0.jpg)](https://youtu.be/B8dwMoS2na0)

**Screencasts** taken during the execution of the experiment:

| Screencasts   |
| ------------- |
[Image 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/1.png) / [Image 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/2.png) / [Image 3](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/3.png) / [Image 4](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/4.png)

**The Big O**

|                   | Best Case     | Average Case   | Worst Case     |
| ----------------- | ------------- | -------------- | -------------- |
| Data Injection     | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_          | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |
| Without Services  | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_           | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_           |
| With Services     | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![e49638](https://placehold.it/15/e49638/000000?text=+)_O(n*factor)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |

***

### **Experiment 3**: Custom queries (engine driven by the user code)

**Video Demo** showing a moment during the execution of the experiment:

**Screencasts** taken during the execution of the experiment:

**The Big O**

|                   | Best Case     | Average Case   | Worst Case     |
| ----------------- | ------------- | -------------- | -------------- |
| Nodes without descriptions | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_          | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |
| Isolated nodes | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_           | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_           |
| A hierarchy is too deep | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![e49638](https://placehold.it/15/e49638/000000?text=+)_O(n*factor)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |
| No node is referred from too many others | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![e49638](https://placehold.it/15/e49638/000000?text=+)_O(n*factor)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |
| Hierarchy Splitter | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![e49638](https://placehold.it/15/e49638/000000?text=+)_O(n*factor)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |

***

**Results: [Detailed results can be checked here.](https://docs.google.com/spreadsheets/d/e/2PACX-1vQmkQimdYfVG_sRA59hpn5YfO_WcRh9lixfy9a9PxVx0EdRUqbi7hamnIGk3BPuCZQV-FsLy1dVuCzS/pubhtml)**

***

Experiments were executed in a laptop computer running MacOS Mojave with an Intel Core i5 processor (1,3 GHz), 8 GB of DDR3 SDRAM (1600MHz), and a PCIe SSD. The Eclipse version is 4.5.2 (Mars.2) running Java SE Runtime Environment version 1.8 (specifically, build 1.8.0-b16).