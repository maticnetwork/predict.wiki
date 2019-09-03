## Exiting before market finalization

Let's say I have k tokens of outcome a. If I start an exit,
* Withdraw k * numTicks dai from Augur wrapped dai contract and buy k shares from main augur market. Might need to add a method in OICash that doesn’t charge fee when withdrawn dai is immediately used to buy shares in a market.
* Transfer k tokens of outcome a to exitor and hold k tokens of other outcomes in the pool. Proper shares per market accounting needs to be maintained here.
* If an exitor withdraws k tokens of outcome b on main, they will be given the tokens already in the pool.

## Exiting after market finalization

* When markets finalize, anyone can call the bridge contract to claim proceeds for any markets that still have winning shares stored in the bridge, these dai would immediately be redeposited into the stub dai contract.
* Let's say I have k tokens of outcome a (winning outcome). If I start an exit,
    1. If the shares are held in pool (i.e. claim proceeds hasn’t been called yet), give them to exitor
    2. else if  claimProceeds has been called, then send user k * winningPayoutValueForThatOutcomeAfterFees dai from a withdraw from the stub dai market.
* Since fee was already charged on this market while claiming the winnings, make sure they shouldn’t be charged again when withdrawing dai from OICash
