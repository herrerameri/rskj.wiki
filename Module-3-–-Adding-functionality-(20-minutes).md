Let's add to our smart contract 2 functions or methods:
* **getGreeting:** it's going to return a greeting, by default *'Hello smart world!'* 
* **changeGreeting:** for changing the current greeting 

Upon creation, each transaction is charged with a certain amount of gas, whose purpose is to limit the amount of work that is needed to execute the transaction and to pay for this execution. In Solidity, we have to write code taking it into account.
So, the resultant code is like this:
![Greeting](img/Greeting.png)

It's a good idea to write the code in Remix (or any online compiler) and then copy+paste it into the Truffle project. 
Now, using the following commands the contract will be re-deployed:

```
truffle compile
truffle migrate --reset
```

In the next [Module](Getting-started-with-RSK-–-step-by-step), we are going to interact with the contract.