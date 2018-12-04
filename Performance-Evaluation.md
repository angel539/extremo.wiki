#### **Experiment Settings**

We generated 2 sets of models using a [random instantiator](https://github.com/atlanmod/mondo-atlzoo-benchmark/tree/master/fr.inria.atlanmod.instantiator) from the AtlanMod team with sizes ranging from 10 to 50.000 objects respectively. We generated 5 models for each size and executed the experiments 3 times. For the [first set](https://drive.google.com/file/d/1KKxrjt_zVijSl11HPoywj7bmgu-o9uOe/view?usp=sharing) we used a meta-model describing [people](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/people.png), while for the [second](https://drive.google.com/file/d/1IQHMD_zJwqmoSY5I_FjmmOzWlupGzZBg/view?usp=sharing) we used a meta-model of [Petri Nets](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/petrinets.png).

Experiments were executed in a laptop computer running MacOS Mojave with an Intel Core i5 processor (1,3 GHz), 8 GB of DDR3 SDRAM (1600MHz), and a PCIe SSD. The Eclipse version is 4.5.2 (Mars.2) running Java SE Runtime Environment version 1.8 (specifically, build 1.8.0-b16). 

***

#### _**Data Injection**_

**1. Performing the experiment**

In a first experiment we gathered all the model elements creating a repository and resources conforming to the common data model. We imported the resource collection using the _EcoreAssistant_, which translates the elements from the EMF technical space into our data model. Then, we measured the execution times for the data injection.

**2. Results**

![Experiment 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/Data%20Injection_Set1.png)![Experiment 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/DataInjection%20_Set2.png)

***

#### _**Predicate-based queries**_

**1. Performing the experiment**

Then, we executed a predicate-based search to force the query to traverse the whole model looking for an object with a concrete name (making the iteration internally, driven by the engine). We performed this query with and without services. Services are functions applied to certain data types that enhace the query mechanism, e.g., with synonym search or inexact matching for strings.

**2. Results**

![Without services](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/WithoutServices.png)![With services](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/WithServices.png)

***

#### _**Custom queries**_

**1. Performing the experiment**

After that, we executed the custom searches presented [in our previous work](https://www.sciencedirect.com/science/article/pii/S1477842417301690). Custom queries make the iteration externally (driven by the user code). They receive the repository selected by the user and perform the operation with the possibility of aggregating the results in semantic groups. Their rationale is to provide the user with more control about how outputs are presented and how the iteration is performed.

**2. Results**

![Isolated Nodes Set 1](
https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/IsolatedNodes_Set1.png)![Isolated Nodes Set 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/IsolatedNodes_Set2.png)

**3. Discussion**

_O(n^2)_

***

#### _**Custom queries**_

**1. Performing the experiment**

> **Video [Demo 1](https://youtu.be/bg-EhvNYQW8) and [2](https://youtu.be/NR8jFdG_ebU)** showing some moments during the execution of the experiment using the tool.

> **Some screencasts** taken during the execution of the experiment:

| Screencasts   |
| ------------- |
[Image 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/5.png) / [Image 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/6.png) / [Image 3](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/7.png) / [Image 4](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/8.png) / [Image 5](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/9.png) / [Image 6](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/10.png)

**2. Results**

_Isolated Nodes_

> **File with raw results:** [Custom Queries Set 1](https://docs.google.com/spreadsheets/d/e/2PACX-1vS0VnwANkyQrgC1h4SKkIMjtgb6rqzsboIm8xyKPqfNvWFooWtbQiM0-lClirescKZM-VueWB01lC7h/pubhtml) / [Custom Queries Set 2](https://docs.google.com/spreadsheets/d/e/2PACX-1vSmkY8Qldnamlb1p_0vccrFJquNFOOiMK9FmgfQyHYyYxBM84-eENWcruV0FYv18JnBtodGI586Mt_E/pubhtml) 

**3. Discussion**

***


> **File with raw results:** [Data Injection](https://docs.google.com/spreadsheets/d/e/2PACX-1vQtA4maqlTdsKk_qJ0FcUDtrYHeu2UetqGjX_8kXyyEb6LEz-GnJ9Jp1lq_9iXs8lCqEULoajFS9D-f/pubhtml) / [Predicate-Based Queries](https://docs.google.com/spreadsheets/d/e/2PACX-1vQjsxK_kDRoWiW3TOgDe4uDDdudUuZyXqopnLcVzJNXCMOyBvZoOJ4qyL9GrUhwiq7pB7ZlZQrLmDvi/pubhtml)

> **[Video Demo](https://youtu.be/B8dwMoS2na0)** showing a moment during the execution of the experiment using the tool.

> **Some screencasts** taken during the execution of the experiment:

| Screencasts   |
| ------------- |
[Image 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/1.png) / [Image 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/2.png) / [Image 3](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/3.png) / [Image 4](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/4.png)




Red values has been discarded from the analysis for being considered peaks during the execution of the evaluation.