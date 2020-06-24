# Task 1: Wallet support for maintaining Token balance 

## PR1 - Data structure expansion and regression test

In this PR let us first change all balance storage into a map. I prefer map over vector as lookup will be relatively faster. Make sure that we are able to store and retrieve TPC balance in the map. We do not worry about other tokens yet. IF all existing tests pass we will be done with this PR.

- Change all ‘CAmount’ into ‘TxColoredCoinBalancesMap’ - classes WalletBalances, WalletTx, CWalletTx
- All the places where balance(tic only) is added or reduced  instead of `balance += x` do `balance[ColorIdentifier()] += x`
- All the places where balance is retrieved, instead of using ‘balance’ use ‘balance[ColorIdentifier()] 

Do not change the return type of APIs like: 
`CAmount GetBalance`
`CAmount GetUnconfirmedBalance`

Compilation will be a challenge in this PR. Although I say a few classes will be affected there may be changes in other places especially RPCs because of the data structure change. Try to make the same changes wherever compilation fails. No new tests are needed. When all unit tests and functional tests pass we can create a PR.

## PR2 - Decode scripts and identify coloured coins belonging to the wallet

Changes done to isMine(), ExtractDestination() and DecodeDestination() should be included in this PR. Since these depend on the implementation of Solver function the results are expected to be valid. Extending these is not complex. But new unit tests are needed to verify that addresses/scripts with colorid and without colorid are identified correctly.


## PR3 - Decode wallet transaction and store Token balance inside the wallet

In this PR we are trying to identify coloured coins belonging to the wallet at transaction level. This is reported using various get balance functions. 

`CWallet::GetLegacyBalance`
`CWallet::GetAvailableBalance`
`CWallet::GetBalance`
`CWallet::GetUnconfirmedBalance`
`CWallet::GetUnconfirmedWatchOnlyBalance`
`CWallet::AvailableCoins`
`ApproximateBestSubset`

Each token transaction added to the node’s mempool will also be added to the wallet by CWallet::AddToWallet.

`AcceptToMemoryPoolWorker`
`-> TransactionAddedToMempool`
`-> SyncTransaction`
`-> AddToWalletIfInvolvingMe`
`-> AddToWallet`

Wherever we changed `balance += x` in  PR 1 should be make colorid aware. Decode the colorid from the scriptpubkey.
The implementation should be context sensitive, In case we want to report the balance of one of the coloured coins, filter and add only the matching outputs. 
`ColorIdentifier cid = GetColorIdFromScript(scriptpubkey)
if(cid == inputColorId)
    balance += x`
In case we are collecting all the balances, add it to the map:
`ColorIdentifier cid = GetColorIdFromScript(scriptpubkey)
   balance[cid[ += x`


**_Unit tests:_**

Outputs of all the affected functions should be tested using transactions with colorid and without colorid. Add tests to ensure the balance map has the correct entries and balances when there are default and coloured outputs from one transaction 



# Task 2: Create Transaction 

Transactions are created from the wallet using one of the following RPCS:

_**sendtoaddress,  sendfrom**_
`-> SendMoney`
`-> CWallet::FundTransaction`
`-> CWallet::CreateTransaction`
`-> Wallet::SelectCoins`
`-> CWallet::SelectCoinsMinConf`
`-> SelectCoinsBnB or KnapsackSolver`

_**FundTransaction, fundrawtransaction, walletcreatefundedpsbt**_
`-> CWallet::FundTransaction`
`-> CWallet::CreateTransaction`
`-> Wallet::SelectCoins`
`-> CWallet::SelectCoinsMinConf`
`-> SelectCoinsBnB or KnapsackSolver`

In the GUI, user may choose the inputs to be used. In this case the color id is also known. When the GUI is updated it should have a new column to show colorid. transaction list sorting should also be based on colorid and transaction id.

_**SendCoinsDialog::on_sendButton_clicked**_
`-> WalletModel::prepareTransaction`
`-> CWallet::CreateTransaction`
`-> Wallet::SelectCoins`
`-> CWallet::SelectCoinsMinConf`
`-> SelectCoinsBnB or KnapsackSolver`

Coin selection is done by the same algorithm in all cases. Class OutputGroup is used to store sets of selected coins. We can filter the coins by colorid while selecting to this group. Add ColorIdentifier to struct OutputGroup - add it as a new input to the constructors. In CWallet::GroupOutputs add colorid to each group

In any case coin selection needs to be colorId aware. All these RPCs have an address which is the scriptpubkey. It may have colorID and OP_COLOR. In case OP_COLOR is found, we need to check whether the wallet contains funds under that colorid. If not reject it. This validation can be done in CWallet::CreateTransaction.
If a valid colorId is found it should be passed down to Wallet::SelectCoins. So add ColorIdentifier parameter to SendMoney, CWallet::FundTransaction,  CWallet::CreateTransaction,  Wallet::SelectCoins. In  Wallet::SelectCoins filter the inputs by colorid, this should be straight forward, just compare the colorid in the coin to that in the new parameter.

**_Unit tests:_**

Enhance coinselector_tests to test with colorid. add colorIdentifier parameter to all add_coin() calls. Add colorID to “tx.vout[nInput].scriptpubkey”

bnb_search_test and knapsack_solver_test must be run for each of the token types. 
Add a loop such that all of the existing tests will be performed on all of the colorIds.
```
std::vector<ColorIdentifier> ColorIdList;
ColorIdList.pushback(ColorIdentifier())
ColorIdList.pushback(/*type1*/)
ColorIdList.pushback(/*type2*)
ColorIdList.pushback(/*type3*)
for(auto &colorID : ColorIdList)
    …
```


## Task 3: Balance reporting RPCs

Create multiple PRs, maybe one for each RPC.

|RPC | Description |
|---|----|
getnewaddress
getaccountaddress
getrawchangeaddress
setlabel
getaccount
getaddressesbyaccount
sendtoaddress
listaddressgroupings
signmessage
getreceivedbyaddress
getreceivedbylabel
getbalance
getunconfirmedbalance
movecmd
sendfrom
sendmany
addmultisigaddress
ListReceived
listreceivedbyaddress
listreceivedbylabel
listtransactions
listaccounts
listsinceblock
gettransaction
abandontransaction
backupwallet
keypoolrefill
walletpassphrase
walletpassphrasechange
walletlock
encryptwallet
lockunspent
listlockunspent
settxfee
getwalletinfo
listwallets
loadwallet
createwallet
unloadwallet
resendwallettransactions
listunspent
fundrawtransaction
signrawtransactionwithwallet
bumpfee
generate
rescanblockchain
getaddressinfo
getaddressesbylabel
listlabels
sethdseed
walletprocesspsbt
walletcreatefundedpsbt

 