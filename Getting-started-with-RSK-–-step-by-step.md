Hello everyone! It’s a really easy-to-follow tutorial to start with RSK Smart Contracts. It’s divided into small modules which duration are between 10 and 30 minutes, so you can organize your time and learn!
First of all, I propose you to mount your own development environment. So, you should get/install:

| Tool| Details|
| :------------- |:-------------|
| **[TESTRPC](https://github.com/ethereumjs/testrpc)** | on memory blockchain |
| **[TRUFFLE](https://github.com/trufflesuite/truffle)**| a framework to deploy and interact with deployed smart contracts|
| **[REMIX](https://remix.ethereum.org/)**| an online Solidity compiler, open the link in browser|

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
Note the word `pragma`. Source files can (and should) be annotated with a so-called version pragma to reject being compiled with future compiler versions that might introduce incompatible changes.
And a tip to learn: the constructor runs only when the contract is created.

So, we have our first smart contract!

### Module 2 – Deploying a smart contract on development environment (30 minutes)

### Module 3 – Deploying a smart contract on RSK (30 minutes)

### Module 4 – Adding functions (20 minutes)

### Module 5 - Interacting with contracts



There are some ways to install and run the RSK node:

 * [Using RskJ Ubuntu Package](#using-rskj-ubuntu-package)
 
 * [Using RskJ Fat (or Uber) JAR](#using-rskj-fat-or-uber-jar) (or compiling it yourself).
 
 * [Using RSK Docker Container](#using-docker-container)
 
 * [Using AWS Marketplace AMI](#launching-the-aws-marketplace-ami)

 * [Using Azure](#launching-azure)

See the [recommended minimum requirements](https://github.com/rsksmart/rskj/wiki/Node-Minimum-Requirements).
