## Connecting Truffle to RSK node
If you don't have a RSK node running you can read [this section to know how to compile and run a node](https://github.com/rsksmart/rskj/wiki/Compile-and-run-a-RSK-node-locally) or [this section to install one](https://github.com/rsksmart/rskj/wiki/Install-RskJ-and-join-the-RSK-Ginger-Testnet).

### Configure Truffle to connect to RSK Node
We've talked before about Truffle configuration and *truffle.js*, it's time to modify this configuration file to interact with our RSK node. Open the file and change the default port to 4444 (this is the RSK node default port)

```` javascript
module.exports = {
  networks: {
    development: {
      host: "localhost",
      port: 4444,
      network_id: "*" // Match any network id
    }
  }
};
````

Go to the command line and call Truffle console by typing ` truffle console `.

We are now connected to RSK node, let's try something easy, get the last block number

```` javascript
web3.eth.blockNumber

70
````
If everything is ok, you will get a number as response (70 in my case) this is the real last block number in the RSK Smart Testnet. We know the number but more important: we know that Truffle is configured correctly and is interacting with our local node through RPC.

## Check our account

So far we didn't care too much about Gas or Bitcoins or anything like that, because in TestRPC we always had a new account with a big balance. Now we are a new client in the RSK Network depending if you we are working in a local network or over the Testnet we may not have a positive balance, but let's find this out.


```` javascript
var myAccount = web3.eth.coinbase;
myAccount;
'0x28fdc38c327f4a3bbdf9501fd3a01ac7228c7af7'
````

The command `web3.eth.coinbase` gives us the address of our current account, now let's get the balance:

```` javascript
web3.eth.getBalance(myAccount);
{ [String: '0'] s: 1, e: 0, c: [ 0 ] }
````

you can also get the balance in Ether:

````javascript
web3.eth.toWei(web3.eth.getBalance(myAccount), 'ether');
000000000.0
````

If you don't have funds (you're in the Testnet for instance) you can get Bitcoins in two ways:

- Mining some blocks
- Getting from a faucet

Of course we could mine some blocks but it may take some time, so let's go to the easy way.
