# BlockSci Improvement Proposal

* **Title: Extend BlockSci to Support Forks**
* Author: Martin Plattner (csat3127@student.uibk.ac.at)
* Status: Draft
* Last update: 2018-10-14

## Table of Contents

<!-- MarkdownTOC autolink="true" autoanchor="true" -->

- [Overview](#overview)
- [Parsing Forks](#parsing-forks)
- [New Class: `BlockchainManager`](#new-class-blockchainmanager)
- [New Config File Format](#new-config-file-format)
- [New Class: `ChainAccessFork` \(Fork-enabled `ChainAccess`\)](#new-class-chainaccessfork-fork-enabled-chainaccess)
- [Cross-Chain Address Clustering](#cross-chain-address-clustering)
- [Open Questions](#open-questions)

<!-- /MarkdownTOC -->

<a id="overview"></a>
## Overview

* **All of this is (early) work-in-progress. Every feedback is welcome!**
    - Please let me know when I misunderstood or forgot something, or if any decisions are bad design/wrong
    - `@todo` marks aspects that I have not considered yet
    - I'll try to update this document continuously when open issues are resolved
* My goal is to enable fork-support for BlockSci efficiently w.r.t memory-consumption + performance
* Main idea so far:
    - The parser parses all selected chains (eg. BTC and BCH) and creates the data/index files
    - The `ChainAccess` class is extended for forked chains to use the correct data files
        + A decision can be made based on the selected block height or transaction index
        + To convey the idea, some pseudo code for fetching a block:
    ```perl
    # ChainAccess class
    getBlock(height) {
        # all forks and block heights can be configured by the user via the DataConfiguration class
        if (height < 478558):          # BCH fork block height
            return btcBlkFile[height]  # use BTC data
        # [else if (<another fork>):]
        else:
            return bchBlkFile[height]  # use BCH data
    }

    # same approach for getTx(index)
    ```
    - This approach should keep the required changes small, as the hook is made at a very low level within BlockSci (?)
    - Backwards-compatibility should be maintained for the API (and currently parsed files)
    - `@todo` Other data classes `ScriptAccess`, `AddressIndex`, `HashIndex`, `MempoolIndex` may need extension too:
        + `ScriptAccess`: I think script data could be combined for both chains
        + `AddressIndex`: An additional field/"column" to identify the chain is probably needed

<a id="parsing-forks"></a>
## Parsing Forks
* The main chain (eg. BTC) is parsed first
* Forks of the main chain (eg. BCH) are parsed on top of (=after) the main chain
    - Nested forks (eg. BTC → BCH → [another fork]) should be supported
* The parser creates separate files for every (both) chain(s), (both within the same directory (?))
    - Storage usage can be optimized for forks by only storing blocks/transactions since the forked block height
        + If that optimization is not implemented immediately, memory-mapping of files could use an offset meanwhile

```
parser_output_files/
├── config.ini               # could hold the fork config to auto-load only with directory path, see below
├── chain/
│   ├── block_bch.dat        # (all) blocks of BCH
│   ├── block_btc.dat        # all blocks of BTC
│   ├── coinbases.dat        # @todo
│   ├── sequence_data.dat    # @todo
│   ├── sequence_index.dat   # @todo
│   ├── tx_data_bch.dat      # (all) transactions of BCH
│   ├── tx_data_btc.dat      # all transactions of BTC
│   ├── tx_hashes.dat        # all
│   ├── tx_index_bch.dat     # tx index file of BCH (tx number -> offset in tx_data_bch.dat)
│   └── tx_index_btc.dat     # tx index file of BTC (tx number -> offset in tx_data_btc.dat)
├── addressesDb/             # @todo (RocksDB)
├── hashIndex/               # @todo (RocksDB)
├── mempool/                 # @todo
├── parser/                  # @todo
└── scripts/                 # @todo
```


<a id="new-class-blockchainmanager"></a>
## New Class: `BlockchainManager`

* New class (both in C++ and Python) that holds and instantiates several (related) chains, eg. BTC and BCH
    - The goal is to make it work for forks, but I image it may also be useful for non-forked chains, eg. BTC and LTC?
    - Not necessarily limited to chains of one parser directory, eg. `[btc, bch]` in /parser/btc and `ltc` in /parser/ltc
* The class could offer an interface similar to Python's `Blockchain`, but applying calls to all loaded/selected chains:
```python
# Python interface
class blocksci.BlockchainManager:
    def getChain(symbol): # get individual Blockchain object (by symbol? eg. "btc")

    # methods of current Blockchain class
    # chains parameter could be an array of chain symbols, eg. ["btc", "bch", "ltc"], defaults to all
    def address_count(address_type: blocksci.address_type, chains=None):
    def filter_blocks(filterFunc, start=None, end=None, cpu_count=8, chains=None):
    def filter_txes(filterFunc, start=None, end=None, cpu_count=8, chains=None):
    def map_blocks(blockFunc, start=None, end=None, cpu_count=8, chains=None):
    def mapreduce_block_ranges(mapFunc, reduceFunc, init=(no default), start=None, end=None, cpu_count=8, chains=None):
    def mapreduce_blocks(mapFunc, reduceFunc, init=(no default), start=None, end=None, cpu_count=8, chains=None):
    def mapreduce_txes(mapFunc, reduceFunc, init=(no default), start=None, end=None, cpu_count=8, chains=None):
    def most_valuable_addresses(chains=None):
    def range(start, end=None, chains=None):
    def reload(chains=None):
```
    - `@todo` The filter functions could return a collection of ranges, one for every chain (?)
        + Something like `{"btc": <BlockRange>, "bch": <BlockRange>, "ltc": <BlockRange>}` for `filter_blocks()`
    - `@todo` This class can/will be extended further. Ideas?

<a id="new-config-file-format"></a>
## New Config File Format

* Loading several related chains w/o passing all chains + fork heights every time, this info has to be stored in a config file
* For higher flexibility I propose the switch to a JSON-based config file with a format like shown below
    - This enables loading all chains easily via `BlockchainManager(path)`
    - Loading just selected classes could be done via `BlockchainManager(path, chains)`
    - Or via instantiating `Blockchain` objects directly for one or more chains
* Backwards-compatibility to the current format should be maintained
* The `DataConfiguration` class is updated accordingly to reflect this new format
* Something like the following could be applicable, what do you think?

```json
{
    "version": 5,
    "chains": [
        {
            "symbol": "btc",
            "path": "/path/to/blocksci/parser/output/bitcoin",
            "forks": [
              {
                  "symbol": "bch",
                  "block_height": 478558
                  "__comment": "path can be derived from the parent class and the symbol, eg. 'tx_data_bch.dat'",
                  "forks": ["/* forks of BCH can go here */"]
              },
              {
                  "symbol": "btg",
                  "block_height": 491407
                  "__comment": "Bitcoin Gold",
              }
            ]
        },
        {
            "symbol": "ltc",
            "path": "path": "/path/to/blocksci/parser/output/litecoin",
        }
    ]
}
```

* `@todo` Instantiation of `Blockchain` and/or `BlockchainManager` (just some ideas):

```python
# Python interface

# option 1: Individual Blockchain objects
bitcoinChain = Blockchain(path); # loads the "main_chain" of the config.json by default
bitcoinChain = Blockchain(path, "bch"); # loads the given chain

# option 2: BlockchainManager via path only
BlockchainManager(path); # loads all chains from config.json
BlockchainManager(path, ["btc", "bch"]); # loads the selected chains from config.json

# pass config dynamically
BlockchainManager({
    "chains": [
        {
            "symbol": "btc",
            "path": "/path/to/blocksci/parser/output/bitcoin",
            "forks": [
                {
                    "symbol": "bch",
                    "block_height": 478558
                    "__comment": "path can be derived from the parent class and the symbol, eg. 'tx_data_bch.dat'",
                    "forks": ["/* forks of BCH can go here */"]
                }
            ]
        }
    ]
});

BlockchainManager.addChain(path); # add chain(s) dynamically
BlockchainManager.addChain(path, ["btg"]); # add selected chain dynamically
```

<a id="new-class-chainaccessfork-fork-enabled-chainaccess"></a>
## New Class: `ChainAccessFork` (Fork-enabled `ChainAccess`)

* This fork-enabled version of `ChainAccess` handles selecting the correct files based on block height or tx index
* Chains without forks can still use the current `ChainAccess` class for better performance (w/o index-/height-based IF)
* This example shows in more detail how I think it can be implemented:

```c++
class ChainAccessFork {
    // idea: [[uptoBlockHeight=478558, use=btcFileMapper], [uptoBlockHeight=-1, use=bchFileMapper],]
    AnyContainer<BlockHeight, FixedSizeFileMapper*<RawBlock>> blockFiles;
    // idea: [[uptoBlockHeight=478558, use=btcFileMapper], [uptoBlockHeight=-1, use=bchFileMapper],]
    AnyContainer<uint32_t, IndexedFileMapper*<AccessMode::readonly, RawTransaction>> txFiles;

    /* @todo: txHashesFile could be one file for both chains. alternative: have a separate file
     * for the forked chain, and query both the main and fork chain file
     */
    FixedSizeFileMapper<uint256> txHashesFile; 
    
    IndexedFileMapper<AccessMode::readonly, uint32_t> sequenceFile; // @todo

    /***********************************************************************************/
    /* change all methods of current ChainAccess to return data from the correct files */
    /***********************************************************************************/

    const RawBlock *getBlock(BlockHeight blockHeight) const {
        reorgCheck();
        for (auto blockFile : blockFiles) {
            if (blockHeight <= blockFile.first) {
                return blockFile.second;
            }
        }
        return blockFile;
    }

    const RawTransaction *getTx(uint32_t index) const {
        for (auto txFile : txFiles) {
            if (index <= txFile.first) {
                return txFile.second.getData(index);
            }
        }
    }

    const uint256 *getTxHash(uint32_t index) const {
        reorgCheck();
        return txHashesFile; // if there is one tx hashes file per chain

        // alternative: separate file for every chain:
        for (auto txHashesFile : txHashesFiles) {
            uint256 txHash = txHashesFiles;
            if (txHash != false) { // check does not work like that, but conveys the idea
                return txHash;
            }
        }
    }
};
```

<a id="cross-chain-address-clustering"></a>
## Cross-Chain Address Clustering
* Once my extension is complete I want to implement cross-chain address clustering to test it on a real-world use case
* Extending clustering to multiple (related) chains should be trivial
    - It envolves merging the clusters of all related chains of interest, eg. BTC + BCH

```python
class blocksci.cluster.ClusterManager:
    # create_clustering can be altered to accept a BlockchainManager object instead of Blockchain
    def create_cross_chain_clustering(
        location: str,
        chains: blocksci.BlockchainManager,
        heuristic: blocksci.heuristics.change.ChangeHeuristic,
        should_overwrite: bool=False):
```

<a id="open-questions"></a>
## Open Questions
* Should memory-mapped file handles be reused between chains or use own instances for every chain?
* Others that I still have to formulate...