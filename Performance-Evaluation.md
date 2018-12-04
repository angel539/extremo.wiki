#### **Introduction**

In this section we report on a set of experiments that illustrate the efficiency and scalability of Extremo. We start by describing their [common setup](https://github.com/angel539/extremo/wiki/Performance-Evaluation#experiment-settings), follow by describing an experiment evaluating
[data injection](https://github.com/angel539/extremo/wiki/Performance-Evaluation#data-injection), performing a set of queries ([predicate-based](https://github.com/angel539/extremo/wiki/Performance-Evaluation#predicate-based-queries) and [custom](https://github.com/angel539/extremo/wiki/Performance-Evaluation#custom-queries)) and the [results obtained](https://github.com/angel539/extremo/wiki/Performance-Evaluation#data-sets-videos-and-screencast).

#### **Experiment Settings**

We generated 2 sets of models using a [random instantiator](https://github.com/atlanmod/mondo-atlzoo-benchmark/tree/master/fr.inria.atlanmod.instantiator) from the AtlanMod team with sizes ranging from 10 to 50.000 objects respectively. We generated 5 models for each size and executed the experiments 3 times. For the [first set](https://drive.google.com/file/d/1KKxrjt_zVijSl11HPoywj7bmgu-o9uOe/view?usp=sharing) we used a meta-model describing [people](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/people.png), while for the [second](https://drive.google.com/file/d/1IQHMD_zJwqmoSY5I_FjmmOzWlupGzZBg/view?usp=sharing) we used a meta-model of [Petri Nets](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/petrinets.png).

Experiments were executed in a laptop computer running MacOS Mojave with an Intel Core i5 processor (1,3 GHz), 8 GB of DDR3 SDRAM (1600MHz), and a PCIe SSD. The Eclipse version is 4.5.2 (Mars.2) running Java SE Runtime Environment version 1.8 (specifically, build 1.8.0-b16). 

[[Go to top]](https://github.com/angel539/extremo/wiki/Performance-Evaluation#introduction)

***

#### _**Data Injection**_ 

**1. Performing the experiment**

In a first experiment we gathered all the model elements creating a repository and resources conforming to the common data model. We imported the resource collection using the _EcoreAssistant_, which translates the elements from the EMF technical space into our data model. Then, we measured the execution times for the data injection.

**2. Results**

![Experiment 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/Data%20Injection_Set1.png)![Experiment 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/DataInjection%20_Set2.png)

**3. Discussion**

Translating model elements from a particular technological space to the common data model presents cuadratic complexity (_$O(n^2)_). These results show that the tool scales well for medium size models, but requires a time in the order of minutes to inject models with sizes bigger than around 40,000 objects. However, please note that data injection is a one-time operation, required only when a new data model set is to be gathered.

[[Go to top]](https://github.com/angel539/extremo/wiki/Performance-Evaluation#introduction)

***

#### _**Predicate-based queries**_ [[Go to top]](https://github.com/angel539/extremo/wiki/Performance-Evaluation#introduction)

**1. Performing the experiment**

Then, we executed a predicate-based search to force the query to traverse the whole model looking for an object with a concrete name (making the iteration internally, driven by the engine). We performed this query with and without services. Services are functions applied to certain data types that enhace the query mechanism, e.g., with synonym search or inexact matching for strings.

**2. Results**

![Without services](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/WithoutServices.png)![With services](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/WithServices.png)

**3. Discussion**

As the query involves a traversal of the repository evaluating a predicate (whose execution time
is typically independent of the model size), it results in a linear time complexity (_O(n)_). 

[[Go to top]](https://github.com/angel539/extremo/wiki/Performance-Evaluation#introduction)

***

#### _**Custom queries**_ [[Go to top]](https://github.com/angel539/extremo/wiki/Performance-Evaluation#introduction)

**1. Performing the experiment**

After that, we executed the custom searches presented [in our previous work](https://www.sciencedirect.com/science/article/pii/S1477842417301690). Custom queries make the iteration externally (driven by the user code). They receive the repository selected by the user and perform the operation with the possibility of aggregating the results in semantic groups. Their rationale is to provide the user with more control about how outputs are presented and how the iteration is performed.

**2. Results**

![Isolated Nodes Set 1](
https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/IsolatedNodes_Set1.png)![Isolated Nodes Set 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/IsolatedNodes_Set2.png)

**3. Discussion**

Custom queries have control over the iteration of the elements, which provides more flexibility. As an example, we show the results obtained for the custom query _Isolated Nodes_ over the two test sets. This query obtaines the set of nodes that do not reference and are not referenced from any other nodes. In set 1 all nodes are isolated, while set 2 contains Petri nets, with two kinds of arcs, and hence the query can detect non-isolated nodes earlier, resulting in faster query times.

[[Go to top]](https://github.com/angel539/extremo/wiki/Performance-Evaluation#introduction)

***

#### _**Data Sets, Videos and Screencast**_ [[Go to top]](https://github.com/angel539/extremo/wiki/Performance-Evaluation#introduction)

Some **video demos** using the tool and performing the experiments:

| Videos        |
| ------------- |
[Demo 1](https://youtu.be/B8dwMoS2na0) / [Demo 2](https://youtu.be/bg-EhvNYQW8) / [Demo 3](https://youtu.be/NR8jFdG_ebU)

Some **screencast** using the tool and performing the experiments:

| Screencasts   |
| ------------- |
[Image 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/1.png) / [Image 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/5.png) / [Image 3](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/8.png) / [Image 4](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/10.png)

Data set with the **results obtained**:

[Data Injection](https://docs.google.com/spreadsheets/d/e/2PACX-1vQtA4maqlTdsKk_qJ0FcUDtrYHeu2UetqGjX_8kXyyEb6LEz-GnJ9Jp1lq_9iXs8lCqEULoajFS9D-f/pubhtml) / 
[Predicate-Based Queries](https://docs.google.com/spreadsheets/d/e/2PACX-1vQjsxK_kDRoWiW3TOgDe4uDDdudUuZyXqopnLcVzJNXCMOyBvZoOJ4qyL9GrUhwiq7pB7ZlZQrLmDvi/pubhtml) / 
[Custom Queries Set 1](https://docs.google.com/spreadsheets/d/e/2PACX-1vS0VnwANkyQrgC1h4SKkIMjtgb6rqzsboIm8xyKPqfNvWFooWtbQiM0-lClirescKZM-VueWB01lC7h/pubhtml) / 
[Custom Queries Set 2](https://docs.google.com/spreadsheets/d/e/2PACX-1vSmkY8Qldnamlb1p_0vccrFJquNFOOiMK9FmgfQyHYyYxBM84-eENWcruV0FYv18JnBtodGI586Mt_E/pubhtml) 

Red values has been discarded from the analysis for being considered peaks during the execution of the evaluation.

[[Go to top]](https://github.com/angel539/extremo/wiki/Performance-Evaluation#introduction)