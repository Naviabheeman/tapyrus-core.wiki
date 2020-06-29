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

Changes done to isMine(), ExtractDestination(), EncodeDestination() and DecodeDestination() should be included in this PR. They all should be able to process colorid in the script/address. Ectract colorid from script/address and create script/address using colorid. New unit tests are needed to verify addresses/scripts with colorid and without colorid.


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

Outputs of all the affected functions should be tested using transactions with colorid and without colorid. Add tests to ensure the balance map has the correct entries and balances when there are default and coloured outputs.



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
- In any case coin selection needs to be colorId aware. All these RPCs have an address which is the scriptpubkey. It may have colorID and OP_COLOR. In case OP_COLOR is found, we need to check whether the wallet contains funds under that colorid. If not reject it. 
- Token change output is simpler than TPC output - it is always *change = token input value - (total token output value)* as token are not paid as fee.
- As coloured transactions need to pay fee in TPC, another input for TPC and output for TPC change should be added to all coloured coin transactions by the wallet. TPC input also goes through the same coin selection. 
- IsDust check should not be done for Token change/output. 

All this need to be done in CWallet::CreateTransaction. 

If a valid colorId is found it should be passed down to Wallet::SelectCoins. So add ColorIdentifier parameter to SendMoney, CWallet::FundTransaction,  CWallet::CreateTransaction,  Wallet::SelectCoins. In  Wallet::SelectCoins filter the inputs by colorid, just compare the colorid in the coin to that in the new parameter.



**_Unit tests:_**

1. Coin Selection test:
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
2. Create transaction test
Add new test cases to wallet_tests to verify
- Token creation - when input is TPC, output address is coloured. verify that a new TPC output for change is added and coloured coin output is present.
- Token spend - when input is coloured, output address is coloured. verify that a new TPC input for fee is added, a new TPC output for change is added, and coloured coin output is present and coloured coin output for change is added if applicable.
- Token burn - when input is coloured, output address is not coloured. verify that a new TPC input for fee is added, a new TPC output for change is added. In case of partial burn coloured coin output is present.
 

## Task 3: Balance reporting RPCs

Create multiple PRs grouping a few rpcs. Wallet RPCs can be tested using WalletTestingSetup. Other RPCs must be tested using python functional tests.  

|RPC | Inputs| Changes |
|---|----|----|
getnewaddress | label and address_type | add new input colorid. use it in EncodeDestination|
getaccountaddress | account | add new input colorid. use it in EncodeDestination and GetLabelDestination|
getrawchangeaddress | address_type | add new input colorid. use it in EncodeDestination|
getaddressesbyaccount| account | add new input colorid. use it in EncodeDestination|
sendtoaddress | |No Change. But test that when the address is coloured address, the token amount is validated and sent|
signmessage | address and message | I think the address should not be coloured. add that check to address validation|
getbalance | account | final output is not a single TPC balance but a list of pairs of available tokens & balances and TPC. update CWallet::GetBalance to return it|
getunconfirmedbalance | | output is similar to getbalance. but only mempool balances are returned. update CWallet::GetUnconfirmedBalance| 
movecmd | |DEPRECATED in bitcoin. Can be removed|
sendfrom| |DEPRECATED in bitcoin. Can be removed|
addmultisigaddress | nrequired, keys, label, address_type | add new input colorid. use it in EncodeDestination|
ListReceived |  | Add colorid to the output. Now address, account, amount, confirmations, label and txids are reported)|
listreceivedbyaddress | |No change. Test that when the address is coloured address it can return the correct balance|
listreceivedbylabel| |No change. Test that when the address is coloured address it can return the correct balance|
listtransactions| | add color id to the output|
listaccounts | |expand the output to list all tokens in all accounts|
lockunspent | |test with coloured outputs|
listlockunspent| |test with coloured outputs|
getwalletinfo | |list the balances as a list  of token:balance pairs in each category|
listunspent | | add colorid to the output. test that it works with coloured input addresses. |
fundrawtransaction | | test with coloured scripts in trout |
signrawtransactionwithwallet | | test with coloured scripts in scriptpubkey and redeem script|
bumpfee | | test with coloured transactions|
getaddressinfo | | add colorid to the output|
walletprocesspsbt| | test with coloured transactions |
walletcreatefundedpsbt| | test with coloured transactions |
importmulti | | test with coloured scripts|
getrawtransaction| | list colorid in the output|
createrawtransaction| |test with coloured input toxins and coloured address outputs|
decoderawtransaction | |  list colorid in the output|
decodescript | | list colorid in the output|
combinerawtransaction| | test with coloured transactions|
signrawtransaction | |DEPRECATED. can be removed signrawtransactionwithwallet  or signrawtransactionwithkey  to be used|
signrawtransactionwithkey | | test with coloured scripts in scriptpubkey and redeem script|
testmempoolaccept| | test with coloured transactions|

 