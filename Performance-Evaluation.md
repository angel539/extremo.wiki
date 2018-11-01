In order to provide an evaluation of the performance of the tool, we generated 12 models using a [random instantiator](https://github.com/atlanmod/mondo-atlzoo-benchmark/tree/master/fr.inria.atlanmod.instantiator) with 10 to 50000 objects respectively of two types (Male and Female) that contain two attributes: name: String and age: int. We imported the 12 models, originally in XMI format to our common data model and we checked that all the imported models maintain all the information from the original sources.

***

Experiments are executed in a laptop computer running MacOS Mojave with an Intel Core i5 processor (1,3 GHz), 8 GB of DDR3 SDRAM (1600MHz), and a PCIe SSD. The Eclipse version is 4.5.2 (Mars.2) running Java SE Runtime Environment version 1.8 (specifically, build 1.8.0-b16).