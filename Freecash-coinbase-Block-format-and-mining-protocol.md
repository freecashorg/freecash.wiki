## Freecash block format inherited from BCH


## Freecash block got improvements include：

1. In Coinbase we add the Governance Fund

- the initial value of mining vout is 25FCH, and will reduce to 80% every one year. After 20 years, mining vout value will be fixed.

- the initial value of Governance Fund is 25FCH, and will reduce to 50% every one year. After 20 years, Governance Fund value will be fixed.

- Governance Fund value was fixed at the 2nd vout in coinbase(n=1)

2. Always use P2PKH in coinbase

## mining protocal improvement:getblocktemplate

what is getblocktemplate: https://en.bitcoin.it/wiki/Getblocktemplate

Because of the change of Freecash Coinbase formate, miner needs more information when use getblocktemplate to construct block data.
we add 'coinbasedevreward' in getblocktemplate out:
```
{
  "capabilities": [
    "proposal"
  ],
  "version": 536870912,
  "previousblockhash": "000000000000003583a01c6f3a102a70f412f7cc3253570a802a926b6e5a71a9",
  "transactions": [
  ],
  "coinbaseaux": {
    "flags": ""
  },
  "coinbasevalue": 2500000000,
  "coinbasedevreward": {
    "value": 2500000000,
    "scriptpubkey": "76a914f1704a9663c1e530f82ca1bc7ff52f0f65abc1ca88ac"
  },
  "longpollid": "000000000000003583a01c6f3a102a70f412f7cc3253570a802a926b6e5a71a94929",
  "target": "0000000000000084360000000000000000000000000000000000000000000000",
  "mintime": 1578059147,
  "mutable": [
    "time",
    "transactions",
    "prevblock"
  ],
  "noncerange": "00000000ffffffff",
  "sigoplimit": 20000,
  "sizelimit": 1000000,
  "curtime": 1578059849,
  "bits": "1a008436",
  "height": 4927
}
```

added coinbasedevreward:
```
"coinbasedevreward": {
    "value": 2500000000,
    "scriptpubkey": "76a914f1704a9663c1e530f82ca1bc7ff52f0f65abc1ca88ac"
  },
```
value was Governance Fund value 
scriptpubkey was P2PKH format pubkey

miner use those 2 params to construct the 2nd vout of coinbase.


One sample of Freecash Coinbase :
[Tx Sample](https://freecash.info/decode?txid=030b7901fb582bbaecb2ebb6441af6de1f764b96e1dab2ce7d59fecbefe8e871)
