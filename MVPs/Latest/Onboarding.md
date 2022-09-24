# Pains of interacting with the blockchain
* buying crypto requires in most cases
  * to have an account on a centralized exchange 
  * rely on 3rd-party services that allow you to instantly top up your account (e.g. Revolut Wallet, Coinbase)
* holding cryptocurrencies requires them to be included in your tax declaration. In Italy, this involves
    * holding values at the beginning of the year
    * holding values at the end of the year
    * average holdings (against prices on January 1st)
* approving all transactions
* cashing out requires interacting with a centralized exchange/3rd party

## Wallet options
* https://celowallet.app/setup
* https://valoraapp.com/
* Any other wallet that can interact with the Celo blockchain

## Buy crypto
* https://ramp.network/. Fess: €2.5 (definitely the cheapest) 
* https://www.simplex.com/. Fees: a lot
* https://www.moonpay.com/buy. Fees: €3.99 (only to cUSD or CELO)


```mermaid
journey
    title Investor journey
    section Onboarding
      Download wallet: 2: investor, us
      Top up wallet: 1: investor, us
      Select projects: 4: investor
      Donate: 4: investor      
    section Project started
      Receive feedback: 5: investor, us
    section Project ended
      Cashback: 5: investor, participant
```

```mermaid
journey
    title Partner journey
    section Onboarding
      Download wallet: 2: partner, us
      Top up wallet: 1: partner, us   
    section Project started
      Receive payments: 5: partner
      Approve checkpoints: 4: partner
      Cash out: 5: partner
```