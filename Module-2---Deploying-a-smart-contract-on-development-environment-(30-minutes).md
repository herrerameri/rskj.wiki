We need TestRPC running. So, open a terminal and write:
```
testrpc
```
Ok, now you have an on memory blockchain running on your PC.

![TestRPC](img/TestrpcRunning.png)

As soon as you run testrpc you can see a list of available accounts that are already created and ready to use, and also the port where TestRPC is running. The default port is *8545*.

We can interact with TestRPC using the RPC protocol or Web3 (this is the Ethereum compatible JavaScript API which implements the Generic JSON RPC spec, a list of the implemented methods can be found [here](https://github.com/ethereumjs/testrpc#implemented-methods)).

You can read step by step here how to connect Truffle to TestRPC, or see the explanation in this [video](https://www.youtube.com/watch?v=c2G1aXxN3fg).