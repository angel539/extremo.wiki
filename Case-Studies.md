### Interest Rate Swaps

_**Domain:**_ Finaltial domain

_**Description:**_ The scope of the language is the modelling of the process involved in the Interest Rate Swaps, a derivative contract in which one stream of future interest payments is exchanged for another one based on a specified amount.

_**List of Resources:**_
1. Projects involved in the [Object Management Group (OMG) Finance Domain Task Force](https://www.omg.org/fdtf/projects.htm) such as [FIBO](https://spec.edmcouncil.org/fibo/);
2. [_Blondie_, the Blockchain Ontology with Dynamic Extensibility](https://hedugaro.github.io/Linked-Blockchain-Data/);
3. Ecore files available on the OMG repository with standard meta-models, such as BMM, BPMN, CMMN, DMN, SBVR and SPEM;
4. [Ecore files freely available in other repositories](https://github.com/Nasdanika/examples/blob/master/org.nasdanika.examples.bank/model/bank.ecore) to describe specific concepts such as **Bank** or **Transaction**

[Download resources](https://github.com/angel539/extremo/tree/gh-pages/resources/finantial-domain).

_**Goal:**_

We aim to produce a meta-model for a DSL supporting models like the one shown here:

```
swap InsuranceSwap{
	legs = [
		leg AustriaLeg{
			entity = "Vienna Ins. Group",
			mediator = BankAustria,
			floatingrate = EURIBOR + 0.04
		},
		leg SpainLeg{
			entity = "Allianz Seguros",
			mediator = BancoSantander,
			fixedrate = 0.06
		}
	]
	transfer(50000, "2018", "2020", 3, EUR)
	service calculateEuribor(): EURIBOR 
}
```
> We will describe a Plain Vanilla Swap between two companies. Thus, it contains two _legs_ or parts involved in the swapping process that must specify the notional principal amount, the start and the end year, the schedule for the payments and the currency (all of them gathered in the _transfer_ entity. In addition, each leg has to choose a type of rate to operate depending on the conditions of the swapping agreement, and a mediator that can be another company or bank.
```
company "Vienna Ins. Group"{...}
company "Allianz Seguros"{...}
bank BankAustria{...}
bank BancoSantander{...}
bank EuropeanCentralBank{...}
account EtherAcnt1{...}
	
execute InsuranceSwappingExecution{
	validator = EuropeanCentralBank,
	tasks = [
		validate InsuranceSwap,
		package InsuranceSwap > SwapPackage,
		verify SwapPackage,
		submit SwapPackage to EtherAcnt1
	]  
}
```
> When a swapping is to be executed (_execute_) an external entity validates the process (_validator_). The execution of the swapping process implies a set of _tasks_ that can refer to other entities. Each task has to be performed in order and after that, the contract can be actually submitted to the ledger defined by an account ensuring the transactions.

_**References:**_
1. [EDM Council](https://edmcouncil.org/)
2. [Definition of finantial contracts using blockchain](https://link.springer.com/article/10.1007/s12599-017-0507-z)
3. ["Swap you", an Special Report from The Economist](https://www.economist.com/special-report/2014/05/13/swap-you)