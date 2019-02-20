### Interest Rate Swaps

_**Domain:**_ Finalcial domain

_**Description:**_ The scope of the language is the modelling of the process involved in the Interest Rate Swaps, a derivative contract in which one stream of future interest payments is exchanged for another one based on a specified amount.

***

_**List of Resources:**_
1. Projects involved in the [Object Management Group (OMG) Finance Domain Task Force](https://www.omg.org/fdtf/projects.htm) such as [FIBO](https://spec.edmcouncil.org/fibo/);
2. [_Blondie_, the Blockchain Ontology with Dynamic Extensibility](https://hedugaro.github.io/Linked-Blockchain-Data/);
3. Ecore files available on the OMG repository with standard meta-models, such as BMM, BPMN, CMMN, DMN, SBVR and SPEM;
4. [Ecore files freely available in other repositories](https://github.com/Nasdanika/examples/blob/master/org.nasdanika.examples.bank/model/bank.ecore) to describe specific concepts such as **Bank** or **Transaction**

[Download resources](https://github.com/angel539/extremo/tree/gh-pages/resources/finantial-domain).

***

[Performance Evaluation of the Resource Collection](https://docs.google.com/spreadsheets/d/1Ow2a2-p3HILjJMuFfI-EedCQ5sTxfENgVdZRRMC7NDM/edit?usp=sharing)

***

_**Goal:**_

We aim to produce a meta-model for a DSL supporting models like the one shown here:

```
swap InsuranceSwap{
	legs = [
		leg AustriaLeg{
			part = "Vienna Ins. Group",
			transfer(accountId1, 50000, "2018", YEARLY , ...),
		},
		leg SpainLeg{
			part = "Allianz Seguros",
			transfer(accountId2, 60000, "2019", ...),
		}
	]
}
```
> We will describe a Plain Vanilla Swap between two companies. Thus, it contains two _legs_ or parts involved in the swapping process that must specify the source account, the notional principal amount, the start year, the schedule for the payments and other parameters (all of them gathered in the _transfer_ entity). 
```
customer "Vienna Ins. Group"{
	accounts = [
		account accountId1{
			number = "ABCD1234",...
		},...
	]}
customer "Allianz Seguros"{...}
normal-account EtherAcnt1{
	address = "XXYYZZ", ...}
	
list-task InsuranceSwappingExecution{
	tasks = [
		validate InsuranceSwap, AustriaLeg, ...
		package InsuranceSwap
		verify InsuranceSwap
	]  
} sender EtherAcnt1
```
> The swapping needs to be executed (_list-task_). The execution of the swapping process implies a set of simple _tasks_ that can refer to other derivatives instruments. Each task has to be performed in order and after that, the contract can be actually sent to the ledger connected to an account ensuring the transactions.

_**Result:**_

Video Demo showing the execution of the case study:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/Qw_P-Wg3xWQ/0.jpg)](https://www.youtube.com/watch?v=Qw_P-Wg3xWQ)

The meta-model has elements originated from the set of ontologies to define derivatives contracts that can be found in the FIBO derivatives collection (such as _Swap_ or _SwapLeg_), elements gathered from different ecores from the banking domain (such as _Transaction_ or _Account_), elements from standard ecores for processing (_CompoundTask_ and _Task_) and elements from the Blondie ontology (such as _EthereumAccount_) to enable the connection. Finally, it contains a set of enumerations created from a list of instances of semantic nodes without descriptions. Then, roughly 90% of the classes in our solution have been obtained by combining different representations and concepts. In addition, most of the _generalization relations_ could be also reused, as well as some of the _association relations_. The rest were added by hand by editing the meta-model as it is usually required. Then, this suggests that Extremo is useful as a help in the construction of a complex meta-model and reusing information from different heterogeneous information sources.

[Resulting Ecore](https://github.com/angel539/extremo/blob/gh-pages/images/case-studies/swaps.ecore)

_**References:**_
1. [EDM Council](https://edmcouncil.org/)
2. [Definition of finantial contracts using blockchain](https://link.springer.com/article/10.1007/s12599-017-0507-z)
3. ["Swap you", an Special Report from The Economist](https://www.economist.com/special-report/2014/05/13/swap-you)