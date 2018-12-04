#### **Experiment Settings**

We generated 2 sets of models using a [random instantiator](https://github.com/atlanmod/mondo-atlzoo-benchmark/tree/master/fr.inria.atlanmod.instantiator) from the AtlanMod team with sizes ranging from 10 to 50.000 objects respectively. We generated 5 models for each size and executed the experiments 3 times. For the [first set](https://drive.google.com/file/d/1KKxrjt_zVijSl11HPoywj7bmgu-o9uOe/view?usp=sharing) we used a meta-model describing [people](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/people.png), while for the [second](https://drive.google.com/file/d/1IQHMD_zJwqmoSY5I_FjmmOzWlupGzZBg/view?usp=sharing) we used a meta-model of [Petri Nets](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/petrinets.png).

Experiments were executed in a laptop computer running MacOS Mojave with an Intel Core i5 processor (1,3 GHz), 8 GB of DDR3 SDRAM (1600MHz), and a PCIe SSD. The Eclipse version is 4.5.2 (Mars.2) running Java SE Runtime Environment version 1.8 (specifically, build 1.8.0-b16). 

***

#### _**Data Injection and Predicate-based queries**_

**1. Performing the experiment**

> **[Video Demo](https://youtu.be/B8dwMoS2na0)** showing a moment during the execution of the experiment using the tool.

> **Some screencasts** taken during the execution of the experiment:

| Screencasts   |
| ------------- |
[Image 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/1.png) / [Image 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/2.png) / [Image 3](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/3.png) / [Image 4](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/4.png)

**2. Results**

_Data Injection_

![Experiment 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/Data%20Injection_Set1.png)![Experiment 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/DataInjection%20_Set2.png)

_Predicate based queries_

![Without services](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/WithoutServices.png)![With services](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/WithServices.png)

> **File with raw results:** [Data Injection](https://docs.google.com/spreadsheets/d/e/2PACX-1vQtA4maqlTdsKk_qJ0FcUDtrYHeu2UetqGjX_8kXyyEb6LEz-GnJ9Jp1lq_9iXs8lCqEULoajFS9D-f/pubhtml) / [Predicate-Based Queries](https://docs.google.com/spreadsheets/d/e/2PACX-1vQjsxK_kDRoWiW3TOgDe4uDDdudUuZyXqopnLcVzJNXCMOyBvZoOJ4qyL9GrUhwiq7pB7ZlZQrLmDvi/pubhtml)

**3. Discussion**

|                   | Best Case     | Average Case   | Worst Case     |
| ----------------- | ------------- | -------------- | -------------- |
| Data Injection     | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_          | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |
| Without Services  | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_           | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_           |
| With Services     | ![c5f531](https://placehold.it/15/c5f531/000000?text=+)_O(n)_          | ![e49638](https://placehold.it/15/e49638/000000?text=+)_O(n*factor)_    | ![ff4500](https://placehold.it/15/ff4500/000000?text=+)_O(n^2)_         |

***

#### _**Custom queries**_

**1. Performing the experiment**

> **Video [Demo 1](https://youtu.be/bg-EhvNYQW8) and [2](https://youtu.be/NR8jFdG_ebU)** showing some moments during the execution of the experiment using the tool.

> **Some screencasts** taken during the execution of the experiment:

| Screencasts   |
| ------------- |
[Image 1](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/5.png) / [Image 2](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/6.png) / [Image 3](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/7.png) / [Image 4](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/8.png) / [Image 5](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/9.png) / [Image 6](https://github.com/angel539/extremo/blob/gh-pages/images/performance-experiment/10.png)

**2. Results**

> **File with raw results:** [Custom Queries Set 1](https://docs.google.com/spreadsheets/d/e/2PACX-1vS0VnwANkyQrgC1h4SKkIMjtgb6rqzsboIm8xyKPqfNvWFooWtbQiM0-lClirescKZM-VueWB01lC7h/pubhtml) / [Custom Queries Set 2](https://docs.google.com/spreadsheets/d/e/2PACX-1vSmkY8Qldnamlb1p_0vccrFJquNFOOiMK9FmgfQyHYyYxBM84-eENWcruV0FYv18JnBtodGI586Mt_E/pubhtml) 

**3. Discussion**

***

Red values has been discarded from the analysis for being considered peaks during the execution of the evaluation.