## Case 1: Interest Rate Swaps

We will expose a case study focus on the finaltial domain.

### Scope of the language:

The scope of the language will be the modelling of the process workflow involved in the Interest Rate Swaps (IR Swaps) between companies inspired by a well-known case study defined by the [EDM Council](https://edmcouncil.org/) and a DSL defined for separating contractual terms from contract execution in [finantial contracts using blockchain](https://link.springer.com/article/10.1007/s12599-017-0507-z). An interest rate swap is a derivative contract in which one stream of future interest payments is exchanged for another one based on a specified account. Then, it is an agreement between two parts. One part will make payments based on the agreed fixed rate, the other one will pay back based on the floating interest. The floating interest is commonly based on an Inter-Bank Offered Rate (IBOR), for example, EURIBOR talking about euros currency or LIBOR if the currency are pounds.

### Set of resources:

We will use a set of resources and descriptions taken from:
1. Projects involved in the [Object Management Group (OMG) Finance Domain Task Force](https://www.omg.org/fdtf/projects.htm) such as [FIBO](https://spec.edmcouncil.org/fibo/);
2. [_Blondie_, the Blockchain Ontology with Dynamic Extensibility](https://hedugaro.github.io/Linked-Blockchain-Data/);
3. Ecore files available on the OMG repository with standard meta-models, such as BMM, BPMN, CMMN, DMN, SBVR and SPEM;
4. [Ecore files freely available](https://github.com/Nasdanika/examples/blob/master/org.nasdanika.examples.bank/model/bank.ecore) to describe specific concepts such as \code{Bank} or \code{Transaction}

The whole set of resources can be found [here](https://github.com/angel539/extremo/tree/gh-pages/resources/finantial-domain).