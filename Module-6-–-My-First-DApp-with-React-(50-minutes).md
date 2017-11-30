The idea is to create a simple DApp for parents. 

They give some money to their children and wish that it can only be spent in some known and allowed places.

## The smart contract
Take a look at the smart contract:

```solc
pragma solidity ^0.4.4;

contract ChildrenWallet {
  WalletAllowed[] public allowed;
  address parents;

  struct WalletAllowed {
    bytes32 name;
    address account;
  }
  
  function ChildrenWallet() {
    parents = msg.sender;
  }

  function addAllowed(bytes32 _name, address _account) returns (bool _success) {

    WalletAllowed memory newAllowed;
    newAllowed.name = _name;
    newAllowed.account = _account;

    allowed.push(newAllowed);
    return true;
  }

  function getAllowedNames() constant returns (bytes32[]) {    
      uint length = allowed.length;
      bytes32[] memory names = new bytes32[](length);

      for (uint i = 0; i < length; i++) {
          names[i] = allowed[i].name;
      }

      return names;
  }

  function getAllowedAddresses() constant returns (address[]) {    
      uint length = allowed.length;
      address[] memory addresses = new address[](length);

      for (uint i = 0; i < length; i++) {
          addresses[i] = allowed[i].account;
      }

      return addresses;
  }

  function buySomething(address _to) constant returns (string) {   
      uint length = allowed.length;
      for (uint i = 0; i < length; i++) {
          if (_to == allowed[i].account) {
            return "You can buy here";
          }
      } 
      return "You can not buy here";    
  }
}

```

It has some interesting parts. Let's analyze them:
- The contract has 2 fields: an array of `WalletAllowed`, to save the places where the children can use their money; and an address called `parents`, to save the parents' address because later maybe we want to restrict some function for being used only for parents.
- There's also one `struct` called `WalletAllowed`. It's like an object that represents an allowed place. 
- On On the constructor function the parents' address is initialized (`msg.sender` is the address who creates the contract).

The functions are:
- addAllowed: for the parents, to add an allowed place/wallet
- getAllowedNames: to get all the allowed names
- getAllowedAddresses: to get all the allowed addresses
- buySomething: to know if it's possible to buy on a given address

Migrate the contracts into a blockchain with `truffle migrate`.

## The frontend with React.js
You'll need [Node JS](https://nodejs.org), version >= 6.
Open a console and run:

```
npm install -g create-react-app
```

and:

```
create-react-app children-wallet
```
It will create a directory called `children-wallet` inside the current folder.
Open this directory with any code editor ([Visual Studio Code](https://code.visualstudio.com/download), [Atom](https://atom.io/) or the one you have).
