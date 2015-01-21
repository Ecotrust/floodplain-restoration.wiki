The [bayesian belief network library](https://github.com/Ecotrust/bayesian-belief-networks) used by this project used the [`.bif`](http://www.cs.cmu.edu/%7Efgcozman/Research/InterchangeFormat/Old/xmlbif02.html) file format standard. This document outlines the structure, interpretation and best practices for editing `.bif` files and is required reading for anyone editing [the underlying model](https://github.com/Ecotrust/floodplain-restoration/blob/master/dst/dst/data/bbn.bif) of the floodplain restoration tool. 


## Preamble

All bif files (for this project) must start with the following. Don't pay much attention to it, it just needs to be there.

```
network unknown {
}
```


## Variable definitions

This is followed by your variable definitions which define 

* the variable name
* the type (always discrete for this project)
* the number of discrete values
* the names of each discrete value

```
variable surrounding_land_use {
  type discrete [ 2 ] { ammenable, unfriendly };
}
```

The example above defines a variable, the `surrounding_land_use` node, which has two discrete values: `ammenable` or `unfriendely`.


## Probability of terminal nodes

For variables which are *not conditional on other variables* we must define their initial state or assumed probabilities. These can be considered the "regional average" - the data used in lieu of user input.

```
probability ( surrounding_land_use ) {
  table 0.40, 0.60;
}
```
This example specifies that the initial `ammenable` state of the `surrounding_land_use` variable is 40% probable while the `unfriendly` state is 60% probable 

## Probability of conditional nodes

For variables dependent on other variable states, we must define a "Conditional Probability Table". 

```
probability ( cost_benefit | public_perception, property_value, contamination_or_hazardous_waste ) {
  (supportive, good_deal, clean) 0.80, 0.20;
  (supportive, good_deal, contaminated) 0.37, 0.63;
  (supportive, costly, clean) 0.47, 0.53;
  (supportive, costly, contaminated) 0.13, 0.87;
  (unfavorable, good_deal, clean) 0.87, 0.13;
  (unfavorable, good_deal, contaminated) 0.03, 0.97;
  (unfavorable, costly, clean) 0.43, 0.57;
  (unfavorable, costly, contaminated) 0.00, 1.00;
}
```

This indicates that the `cost_benefit` variable is dependent on the state of three other variables: `public_perception`, `property_value`, and `contamination_or_hazardous_waste`. Every combination of inputs must be represented on a separate line. 

As an example, the line 
```
(supportive, costly, contaminated) 0.13, 0.87;
```
indicates that a suitable cost benefit is 13% probable given that the public is supportive but the property is costly and contaminated.

Note that the probabilities typically add to `1.0` in the case of two mutually exclusive yet comprehensive set of discrete states. But they do not necessarily have to. 

## Modeling expert opinion in a BBN

http://lup.lub.lu.se/luur/download?func=downloadFile&recordOId=3866733&fileOId=3866740