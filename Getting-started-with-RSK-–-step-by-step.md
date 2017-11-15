Hello everyone! It’s a really easy-to-follow tutorial to start with RSK Smart Contracts. It’s divided into modules which duration are between 20 and 40 minutes.
First of all, I propose you to mount your own development environment. So, you should get/install:

| Tool| Details|
| :------------- |:-------------|
| **[TESTRPC](https://github.com/ethereumjs/testrpc)** | on memory blockchain |
| **[TRUFFLE](https://github.com/trufflesuite/truffle)**| a framework to deploy and interact with deployed smart contracts|
| **[REMIX](https://remix.ethereum.org/)**| an online Solidity compiler, only open the URL on a browser|

It’s a good idea to start with TestRPC because on a real blockchain we should wait miners to include our transactions on a block and then we could query over our data. With TestRPC (and because it’s a local and on memory blockchain) we would see our changes on blockchain as an instantly operation.

### Module 1 – Saying hello to the smart world (10 minutes)
1) Open Remix. 
2) You can see a default contract written in Solidity, the HelloWorld smart contract. Easy to understand! 
```solidity
pragma solidity ^0.4.4;
contract HelloWorld {

    function HelloWorld() {
        
    }
}   
```

Note the words:
* `pragma`: to say which Solidity version use to compile
* `contract`: to say

And a tip to learn: the constructor function runs once when the contract is deployed.

3) 	

