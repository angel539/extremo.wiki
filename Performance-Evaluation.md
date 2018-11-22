### **Experiment Settings**

In order to provide an evaluation about the performance of the tool, we generated 2 sets of 12 models using a [random instantiator](https://github.com/atlanmod/mondo-atlzoo-benchmark/tree/master/fr.inria.atlanmod.instantiator) with 10 to 50000 objects respectively. The models were generated according to two metamodels.

**Model Set #1 (without cross-references)**: [Metamodel "Persons"](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/persons.png). These models contain elements of two types (Male and Female) with two attributes: [name: String, age: int]. Entities were generated without relations between them, that means, containing isolated elements. [[models](https://drive.google.com/file/d/1KKxrjt_zVijSl11HPoywj7bmgu-o9uOe/view?usp=sharing)]

**Model Set #2 (with cross-references)**: [Metamodel "Petri Nets"](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/petrinets.png). These models contain nodes of two types (Places and Transitions) interrelated with arcs of two types to represent the arcs from places to transitions and vice versa. [[models](https://drive.google.com/file/d/1IQHMD_zJwqmoSY5I_FjmmOzWlupGzZBg/view?usp=sharing)]

***

### **Experiment 1 and 2**: Data Injection and Predicate-based queries (with and w/o services)

**The Big O Analysis**

|                   | Best Case     | Average Case   | Worst Case     |
| ----------------- | ------------- | -------------- | -------------- |
| Data Injection     | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_          | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |
| Without Services  | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_           | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_           |
| With Services     | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![e49638](https://placehold.it/15/e49638/000000?text=+)_O(n*factor)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |

**Video Demo** showing a moment during the execution of the experiment:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/B8dwMoS2na0/0.jpg)](https://youtu.be/B8dwMoS2na0)

**Screencasts** taken during the execution of the experiment:

| Screencasts   |
| ------------- |
[Image 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/1.png) / [Image 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/2.png) / [Image 3](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/3.png) / [Image 4](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/4.png)

***

**Results obtained:**

[Data Injection](https://docs.google.com/spreadsheets/d/e/2PACX-1vQtA4maqlTdsKk_qJ0FcUDtrYHeu2UetqGjX_8kXyyEb6LEz-GnJ9Jp1lq_9iXs8lCqEULoajFS9D-f/pubhtml) / 
[Predicate-Based Queries](https://docs.google.com/spreadsheets/d/e/2PACX-1vQjsxK_kDRoWiW3TOgDe4uDDdudUuZyXqopnLcVzJNXCMOyBvZoOJ4qyL9GrUhwiq7pB7ZlZQrLmDvi/pubhtml)

***

### **Experiment 2**: Results obtained for the Custom queries (engine driven by the user code)

**The Big O Analysis**

|                   | Best Case     | Average Case   | Worst Case     |
| ----------------- | ------------- | -------------- | -------------- |
| Nodes without descriptions | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_          | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |
| Isolated nodes | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_           | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_           |
| Nodes too deep | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![e49638](https://placehold.it/15/e49638/000000?text=+)_O(n*factor)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |
| Nodes referred from too many others | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![e49638](https://placehold.it/15/e49638/000000?text=+)_O(n*factor)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_ |
| Nodes Splitter | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![e49638](https://placehold.it/15/e49638/000000?text=+)_O(n*factor)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_ |

**Video Demos** showing a moment during the execution of the experiment:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/bg-EhvNYQW8/0.jpg)](https://youtu.be/bg-EhvNYQW8)

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/NR8jFdG_ebU/0.jpg)](https://youtu.be/NR8jFdG_ebU)

**Screencasts** taken during the execution of the experiment:

| Screencasts   |
| ------------- |
[Image 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/5.png) / [Image 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/6.png) / [Image 3](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/7.png) / [Image 4](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/8.png) / [Image 5](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/9.png)

***

**Results obtained:**

[Custom Queries](https://docs.google.com/spreadsheets/d/e/2PACX-1vS0VnwANkyQrgC1h4SKkIMjtgb6rqzsboIm8xyKPqfNvWFooWtbQiM0-lClirescKZM-VueWB01lC7h/pubhtml)

***

Experiments were executed in a laptop computer running MacOS Mojave with an Intel Core i5 processor (1,3 GHz), 8 GB of DDR3 SDRAM (1600MHz), and a PCIe SSD. The Eclipse version is 4.5.2 (Mars.2) running Java SE Runtime Environment version 1.8 (specifically, build 1.8.0-b16).