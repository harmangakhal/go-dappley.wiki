# Smart Contract API Reference

The list below contains the global objects available to smart contract and their methods.
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Blockchain](#blockchain)
  - [verifyAddress](#verifyaddress)
- [LocalStorage](#localstorage)
  - [set](#set)
  - [get](#get)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Blockchain
Blockchain provides methods for querying blockchain and requesting

#### verifyAddress
```ts
verifyAddress(address: string): boolean
```
> `address`: string representation of a wallet address

Returns `true` if the `address` can be decoded to a valid public key hash; `false` otherwise.

### LocalStorage
LocalStorage provides access to storage locations exclusive to each contract. Data is retained until the contract is closed.

#### set
```ts
set(key: string, value: any)
```
> `key`: a unique string used to identify the stored value
> `value`: a Javascript object to be stored

Store a Javascript object into the local storage.

#### get
```ts
get(key: string): any
```
> `key`: the key

Returns the stored Javascript object identified by the key.
