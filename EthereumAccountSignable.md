`EthereumAccountSignable` extends [`EthereumAccount`](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount)

⚠ Don't be dumb with your private keys! ⚠

Properties:
* ([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString)) `address`: The account's address.
* ([Buffer](https://github.com/ARitz-Cracker/arc-web3/wiki/Buffer)) `privKey`: The account's private key 32 bytes long
* ([Buffer](https://github.com/ARitz-Cracker/arc-web3/wiki/Buffer)) `pubKey`: The account's ECDSA public key in uncompressed form. 65 bytes long

Methods:
* [constructor](#)
* [balance](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount#promisebignumber-ethereumaccountbalancenumber)


***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([SubmittedTransaction](https://github.com/ARitz-Cracker/arc-web3/wiki/SubmittedTransaction)) EthereumAccountSignable.transfer(EthereumAccount || [AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString),[BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber))

Transfers some wei to the specified account.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber)) EthereumAccountSignable.balance([[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)])

Returns the accounts balance. You can specify a block number if you wish to look up historical balance. If no arguments are given, it will return the latest balance.
```js
// No example. (Feel free to suggest one!)
```
