# Guidelines 

From https://docs.soliditylang.org/en/v0.8.16/solidity-by-example.html.

It is a good guideline to structure functions that interact with other contracts (i.e. they call functions or send Ether) into three phases:
1. checking conditions
2. performing actions (potentially changing conditions)
3. interacting with other contracts

If these phases are mixed up, the other contract could call back into the current contract and modify the state or cause effects (ether payout) to be performed multiple times.If functions called internally include interaction with external contracts, they also have to be considered interaction with external contracts.

An example:
```mermaid
sequenceDiagram
    participant Alice
    participant BobContract
    participant TomContract
    Alice->>BobContract: DoSomething
    loop Conditions
        BobContract->>BobContract: is that something doable?
    end
    loop Effects
        BobContract->>BobContract: do something
    end
    loop Interactions
        BobContract->>TomContract: do something else
    end    
```