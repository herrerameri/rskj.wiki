
### Running TestRPC

Once TestRPC is installed in your local environment you can call it just typing:

```
testrpc
```

![img](img/TestrpcRunning.png)

As soon as you run testrpc you can see a list of available accounts that are already created and ready to use, and also the port where TestRPC is running. The default port is *8545*.

We can interact with TestRPC using the RPC protocol or Web3 (this is the Ethereum compatible JavaScript API which implements the Generic JSON RPC spec, a list of the implemented methods can be found [here](https://github.com/ethereumjs/testrpc#implemented-methods)).

You can read step by step here how to connect Truffle to TestRPC, or see the explanation in this [video](https://www.youtube.com/watch?v=c2G1aXxN3fg).


## Starting Truffle

We will use some basic truffle commands:

```javascript
truffle init
truffle compile
truffle test
truffle migrate
```

## Init a new Truffle project

Open a console an run:
```javascript
truffle init
```

This command will create a new Truffle project, basically a set of sample files organized in folders ready to use, it also includes unit tests.
Open the created project with the editor/compiler you have.

### Verifying Truffle configuration
We've mentioned early that Truffle can interact with any software that implements the RPC protocol, now we want to connect it to TestRPC, the only thing we have to configure is the port (since we are running both in our local environment) there's a file in the project root directory called *truffle.js* that look like this:

````javascript
module.exports = {
  networks: {
    development: {
      host: "localhost",
      port: 8545,
      network_id: "*" // Match any network id
    }
  }
};
````

check the *port* property this must match TestRPC port, in most cases it is 8545.

Now we are ready to test our project.

## Truffle project

As we've mentioned when we ran `truffle init`  a new Truffle project was created, taking a look to the directory we see the *truffle.js* file that we've seen before and also 3 additional folders:

* contracts: inside this folder there are sample contracts created by the `truffle init` commad, we will add our own contracts here.
* migrations: inside this folder there's a special contract that publish the contracts.
* test: here, there are the unit tests for the contracts

and the *truffle.js* file.

### Our smart hello world
Open the console and move into the folder with the Truffle project. There, type this helper method to scaffold a new contract. Name must be camel-case:

```
truffle create contract HelloWorld
```

Now, you can see a new .sol file into `contracts` directory, called 'HelloWorld'

![TruffleHelloWorld](img/TruffleHelloWorld.png)

For Truffle takes into account our contract when deploying it in the blockchain, it is necessary to modify 'migrations/2_deploy_contracts.js' file, adding this lines:

```
var HelloWorld = artifacts.require("./HelloWorld.sol");

module.exports = function(deployer) {
  ...
  deployer.deploy(HelloWorld);
};
```

### Playing around
A good start point is analyze the sample code, so first let's compile it.

`truffle compile` 

When we run this command Truffle calls Solc compiler and compiles all the *.sol* files inside the *contracts* directory.

After compiling our *Solidity* code becomes *bytecode* and a .json file is created for each contract inside a new directory called *build*.

There's a *migrations* contract that in charge of publishing our contracts in the blockchain.
The most important contract in the default proyect created by Truffle is called *MetaCoin*, so examine the *build* directory and open the *MetaCoin* file.
This is just a .json file with the interface of our contract (the complete set of operations and properties of our contract) and the bytecodes that is 'runnable' part.
