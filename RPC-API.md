
# RPC API Reference
## List of APIs
### RPC
- [GetVersion](#getversion)
- [GetBalance](#getbalance)
- [GetBlockchainInfo](#getblockchaininfo)
- [GetUTXO](#getutxo)
- [GetBlocks](#getblocks)
- [GetBlockByHash](#getblockbyhash)
- [GetBlockByHeight](#getblockbyheight)
- [SendTransaction](#sendtransaction)
- [SendBatchTransaction](#sendbatchtransaction)
- [GetNewTransactions](#sendtransaction)
- [GetAllTransactionsFromTxPool](#getalltransactionsfromtxpool)
- [Subscribe](#subscribe)

### RPC Admin
- [AddPeer](#addpeer)
- [Send](#send)
- [GetPeerInfo](#getpeerinfo)
- [SendFromMiner](#sendfromminer)
- [AddProducer](#addproducer)
- [UnlockWallet](#unlockwallet)

### RPC Metrics
- [GetStats](#getstats)
- [GetNodeConfig](#getnodeconfig)
- [SetNodeConfig](#setnodeconfig)

## API Usage
### GetVersion
#### Description
Get the RPC API version running on the node.
#### Parameters
| Field | Description |
|---|---|
| `proto_version` ||

#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `proto_version` ||
| `server_version` ||

##### Errors
`INVALIDARGUMENT` - proto version given is invalid

`UNIMPLEMENTED` - major version mismatch

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### GetBalance
#### Description
Retrieve the balance of a wallet.
#### Parameters
| Field | Description |
|---|---|
| `address` |wallet address|

#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `amount` |balance amount in the wallet|

##### Errors
`INVALIDARGUMENT` - address given is invalid

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### GetBlockchainInfo
#### Description
Get blockchain information.
#### Parameters
None
#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `tail_block_hash` |hash of the current tail block|
| `block_height` |height of the blockchain|

##### Errors
`INTERNAL` - error getting the tail block

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### GetUTXO
#### Description
Retrieve the UTXOs in a wallet.
#### Parameters
| Field | Description |
|---|---|
| `address` |wallet address|

#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `utxos` |an array of [UTXO](#utxo)|
| `block_headers` |an array of [block headers](#blockheader)|

##### Errors
`INVALIDARGUMENT` - address given is invalid

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### GetBlocks
#### Description
Retrieve a series of blocks from the blockchain.
#### Parameters
| Field | Description |
|---|---|
| `start_block_hashes` |hash of the block to retrieve from, in an array; user may include more hashes in the array as fallback - the first block hash found in the current blockchain is used as the starting block; use genesis block if none of the given hashes exists|
| `max_count` |number of subsequence blocks to retrieve since the starting block (500 max)|

#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `blocks` |an array of [blocks](#block); number of blocks received may be less than `max_count` because you have reached the tail of the blockchain|

##### Errors
`INVALIDARGUMENT` - maxCount exceeds the maximum count allowed (500)

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### GetBlockByHash
#### Description
Retrieve the block from blockchain given its hash.
#### Parameters
| Field | Description |
|---|---|
| `hash` |hash of the block to retrieve|

#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `block` |the requested [block](#block)|

##### Errors
`NOTFOUND` - block with the given hash is not found from the blockchain

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### GetBlockByHeight
#### Description
Retrieve the block at the given height in the current blockchain.
#### Parameters
| Field | Description |
|---|---|
| `height` |height of the desired block|

#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `block` |the requested [block](#block)|

##### Errors
`NOTFOUND` - no block is found at the given height in the current blockchain

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### SendTransaction
#### Description
Submit a transaction.
#### Parameters
| Field | Description |
|---|---|
| `transaction` |a single [transaction](#transaction) to submit; created and signed on the client side (see example below)|

#### Returns
##### Success
`OK`
(response contains no additional fields)

##### Errors
`INVALIDARGUMENT` - transaction is malformed

`FAILEDPRECONDITION` - transaction cannot be verified (e.g. inputs are invalid/unsigned)

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### SendBatchTransaction
#### Description
Submit a series of transactions, especially when transactions are dependent (e.g. the input is the output of another).
#### Parameters
| Field | Description |
|---|---|
| `transactions` |an array of [transactions](#transaction) to submit; each created and signed on the client side (see example below)|

#### Returns
##### Success
`OK`
(response contains no additional fields)

##### Errors
`UNKNOWN` - one or more transactions cause an error; details in an array of [`sendTransactionStatus`](#sendtransactionstatus):

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### GetNewTransaction
#### Description
Retrieve to the next transaction to be pushed to the transaction pool.
#### Parameters
(no additional field is required in the request)

#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `transaction` |a new [transaction](#transaction) added to the transaction pool|

##### Errors
There could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### GetAllTransactionsFromTxPool
#### Description
Retrieve all transactions in the transaction pool.
#### Parameters
(no additional field is required in the request)

#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `transactions` |an array of all [transactions](#transaction) in the transaction pool|

##### Errors
There could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### Subscribe
#### Description
Subscribe to an event in the network.
#### Parameters
| Field | Description |
|---|---|
| `topics` |an array of event topics (string) to subscribe|

#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `data` |data returned after the event is triggered|

##### Errors
There could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

## RPC Admin API
### AddPeer
#### Description
Connect the node to a new peer.
#### Parameters
| Field | Description |
|---|---|
| `fullAddress` |  full address of the new peer |
#### Returns
##### Success
`OK`
(response contains no additional fields)

##### Errors
`INVALIDARGUMENT` - the full address is invalid

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### GetPeerInfo
#### Description
Get a list of peers that the node communicates with.
#### Parameters
(no additional field is required in the request)
#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `peerList` |a [list of peers](#peerlist) that the node communicates with|

##### Errors
No error is expected apart from [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### AddProducer
#### Description
Register a new block producer to the network.
#### Parameters
| Field | Description |
|---|---|
| `address` |address of the new block producer|
#### Returns
##### Success
`OK`
(response contains no additional fields)

##### Errors
`INVALIDARGUMENT` - address is invalid

`FAILEDPRECONDITION` - already a producer or producer list is full

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### Send
#### Description
Request to send a transaction from a wallet on the server.
#### Parameters
| Field | Description |
|---|---|
| `from` |sender address of the wallet|
| `to` |receiver address|
| `amount` |amount to send|
| `walletPath` |path to the wallets on the node|
| `tip` |tip of the transaction|
| `data` |data to send with the transaction|
#### Returns
##### Success
`OK`

| Field | Description |
|---|---|
| `contractAddr` |contract address of the deployed smart contract (if any)|
| `txid` |ID of the transaction created|

##### Errors
`INVALIDARGUMENT` - send amount or from/to address is invalid

`UNKNOWN` - error loading wallets from the wallet path

`NOTFOUND` - sender wallet is not found

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### SendFromMiner
#### Description
Request fund from the producer's wallet.
#### Parameters
| Field | Description |
|---|---|
| `to` |receiver address|
| `amount` |amount to send|
#### Returns
##### Success
`OK`
(response contains no additional fields)

##### Errors
`INVALIDARGUMENT` - amount or receiver's address is invalid, or the node is not a producer

`FAILEDPRECONDITION` - producer's wallet does not have sufficient fund for the requested amount

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### UnlockWallet
#### Description
Unlock the node's client wallets for 5 minutes.
#### Parameters
(no additional field is required in the request)
#### Returns
##### Success
`OK`
(response contains no additional fields)

##### Errors
`INTERNAL` - error loading the wallets

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

## RPC Metrics Service API
### GetStats
#### Description
Retrieve Node Statistics.
#### Parameters
(no additional fields are required in the request)
#### Returns
##### Success
| Field | Description |
|---|---|
| `stats` | a new [stats](#Metrics) instance |

##### Errors

No errors are expected apart from [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### GetNodeConfig
#### Description
Retrieve Node Configuration.
#### Parameters
(no additional fields are required in the request)
#### Returns

##### <a name="GetNodeConfig-Success"></a>Success
| Field | Description |
|---|---|
| `txPoolLimit` | transaction pool size limit in KB |
| `blkSizeLimit` | block size limit in KB |
| `maxConnectionOut` | maximum number of outgoing connections to peer nodes |
| `maxConnectionIn` | maximum number of incoming connections to peer nodes |
| `producerAddress` | the unique identifier of the node's block producer |
| `producers` | list of `producerAddress` in a DPOS dynasty |
| `maxProducers` | maximum number of producers in a DPOS dynasty |
| `IPFSAddress` | IPFS Address of the node (aka `fullAddress`) |
| `RPCPort` | port number at which these RPC services run on |

##### Errors

No errors are expected apart from [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).

### SetNodeConfig
#### Description
Set Node Configuration.
#### Parameters
| Field | Description |
|---|---|
| `updatedConfigs` | a set of `ConfigType`'s representating the parameters containing values to updated. (`ConfigType`'s : `TX_POOL_LIMIT`, `BLK_SIZE_LIMIT`, `MAX_CONN_OUT`, `MAX_CONN_IN`, `MAX_PRODUCERS`, `PRODUCERS`)|
| `txPoolLimit` | transaction pool size limit in KB |
| `blkSizeLimit` | block size limit in KB |
| `maxConnectionOut` | maximum number of outgoing connections to peer nodes |
| `maxConnectionIn` | maximum number of incoming connections to peer nodes |
| `maxProducers` | maximum number of producers in a DPOS dynasty |
| `producers` | list of `producerAddress` in a DPOS dynasty |

#### Returns
##### Success
Same as [GetNodeConfig](#GetNodeConfig-Success).

##### Errors

`INVALIDARGUMENT` - the `updateConfigs` must be valid, `maxProducer` and `producers` can only be set under the `DPOS` consensus algorithm, and `producers` - must be all be valid, contain at most `maxProducer` of them as well as contain no duplicates.

Apart from these errors, there could be [general errors](https://grpc.io/docs/guides/error.html#general-errors) and [network failures](https://grpc.io/docs/guides/error.html#network-failures).


## Sample Code
The sections below give examples using the RPC APIs in Go.

Click [here](http://avi.im/grpc-errors/) for more details on handling RPC response status/error in all supported languages.

### RPC API
This sample code in Go gets the block at height 2381 from the node
```go
package main  

import (  
	"context"  
	"fmt"  
	"log"  

	"github.com/gogo/protobuf/proto"  
	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"  
	"google.golang.org/grpc/status"

	"github.com/dappley/go-dappley/rpc/pb"  
)  

//rpcPort should be configured to the rpc server port  
const rpcPort = 50051

func Main(){  
	var conn *grpc.ClientConn  
	conn, err := grpc.Dial(fmt.Sprint(":",rpcPort), grpc.WithInsecure())  
	if err!=nil {  
		log.Panic(err)  
	}  
	defer conn.Close()  

	c := rpcpb.NewRpcServiceClient(conn)
	response, err := c.RpcGetBlockByHeight(
		context.Background(),
		&rpcpb.GetBlockByHeightRequest{
			Height: 2381
		},
	)  
	if err != nil {  
		st := status.Convert(err)
		switch st.Code() {
		case codes.NotFound:
			log.Panicf("Block not found: %s", st.Message())
		default:
			log.Panic(st.Message())
		}
	}  
	fmt.Println(proto.MarshalTextString(response))
}
```

### RPC Admin API
This sample code adds a peer to the node
```go
package main  

import (  
	"context"  
	"fmt"  
	"log"  

	"github.com/gogo/protobuf/proto"  
	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"  
	"google.golang.org/grpc/status"

	"github.com/dappley/go-dappley/rpc/pb"  
)  

//rpcPort should be configured to the rpc server port
const rpcPort = 50051

func Main(){  
	var conn *grpc.ClientConn  
	conn, err := grpc.Dial(fmt.Sprint(":",rpcPort), grpc.WithInsecure())  
	if err!=nil {  
		log.Panic(err)  
	}  
	defer conn.Close()  

	c := rpcpb.NewAdminServiceClient(conn)
	response, err := c.RpcAddPeer(
		context.Background(),
		&rpcpb.AddPeerRequest{
			FullAddress: "/ip4/127.0.0.1/tcp/12345/ipfs/QmT5oB6xHSunc64Aojoxa6zg9uH31ajiAVyNfCdBZiwFTV"
		},
	)  
	if err != nil {  
		st := status.Convert(err)
	// Note that admin service RPCs return UNAUTHETICATED if client and server are not on the same host
		switch st.Code() {
		case codes.Unauthenticated:
			log.Panicf("Client is unauthenticated: %s", st.Message())
		case codes.InvalidArgument:
			log.Panicf("Invalid input: %s", st.Message())
		default:
			log.Panic(st.Message())
		}
	}  
	fmt.Println(proto.MarshalTextString(response))
}
```

### RPC Metrics API
This sample code fetches the current node configuration.
```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/gogo/protobuf/proto"
	"google.golang.org/grpc"
	"google.golang.org/grpc/status"

	rpcpb "github.com/dappley/go-dappley/rpc/pb"
)

//rpcPort should be configured to the rpc server port
const rpcPort = 50050

func main() {
	var conn *grpc.ClientConn
	conn, err := grpc.Dial(fmt.Sprint(":", rpcPort), grpc.WithInsecure())
	if err != nil {
		log.Panic(err)
	}
	defer conn.Close()

	c := rpcpb.NewMetricServiceClient(conn)
	response, err := c.RpcGetNodeConfig(
		context.Background(),
		&rpcpb.MetricsServiceRequest{},
	)
	if err != nil {
		st := status.Convert(err)
		log.Panic(st.Message())
	}
	fmt.Println(proto.MarshalTextString(response))
}
```

## Appendix

### Data Structures
#### UTXO
| Field | Description |
|---|---|
|`amount`|amount of the UTXO|
|`public_key_hash`|public key hash of the wallet address|
|`txid`|ID of the transaction where the UTXO is generated|
|`tx_index`|index of the UTXO in the array of transaction outputs|

#### BlockHeader
| Field | Description |
|---|---|
|`hash`|hash of the block|
|`previous_hash`|hash of the previous block|
|`nonce`|nonce used in producing the hash|
|`timestamp`|timestamp of when the block is produced|
|`signature`|signature of the producer|
|`height`|height of the block in blockchain|

#### Block
| Field | Description |
|---|---|
|`header`|[block header](#blockheader)|
|`transactions`|an array of [transactions](#transaction)|
|`parent_hash`|hash of the previous block|

#### Transaction
| Field | Description |
|---|---|
|`id`|ID of the transaction|
|`vin`|an array of [transaction inputs](#txinput)|
|`vout`|an array of [transaction outputs](#txoutput)|
|`tip`|tip of the transaction|

#### TXInput
| Field | Description |
|---|---|
|`txid`|ID of the transaction where the UTXO is generated|
|`vout`|index of the UTXO in the array of transaction outputs|
|`signature`|signature of the wallet|
|`public_key`|public key of the wallet|

#### TXOutput
| Field | Description |
|---|---|
|`value`|value of the transaction output|
|`public_key_hash`|public key hash of the receiving wallet address|
|`contract`|smart contract script if the transaction is a smart contract transaction|

#### SendTransactionStatus
| Field | Description |
|---|---|
|`txid`|ID of the transaction|
|`code`|RPC status code indicating the result of sending the transaction|
|`message`|message about the status|

#### Peerlist
| Field | Description |
|---|---|
|`peer_list`|an array of [peers](#peer)|

#### Peer
| Field | Description |
|---|---|
|`id`|ID of the peer|
|`addresses`|addresses of the peer|
|`latency`|latency measured as the RTT of a ping between the node and it's peer|

#### Metrics
| Field | Description |
| --- | --- |
| `dataStore`| generates and stores timeseries data of [stat](#stat)'s at a fixed interval |
| `peers` | list of [peers](#peer) |
| `blockStats` | the number of transactions per block and the block height for blocks produced by the node in the last 2 hours |

#### DataStore
| Field | Description |
| --- | --- |
| `metrics` | key-value pair mapping metric name to a list of [stat](#stat)'s |

#### Stat
| Field | Description |
| --- | --- |
| `transactionPoolSize` | number of transactions in the transaction pool |
| `memoryStats` | number of bytes of heap used (`heapUsed`) and availiable (`heapSys`) for the `dapp` process |
| `cpuPercentage` | the percentage of the CPU time the node's `dapp` process takes up |
| `forkStats` | number of forks in the blockchain (`numForks`) and the length of the longest fork (`longestFork`) |
