Ok, it's the moment to interact with the deployed contract.
First of all, we have to know that every interaction is a **promise**, so asynchronic. 
Let's open the console:

```javascript
truffle console
```

Inside the console, we can get a contract reference.

```javascript
var helloWorldContract;
HelloWorld.deployed().then(function(contract){ helloWorldContract = contract; });
```

With this reference let's get the default greeting, calling the **getGreeting** function.

```javascript
helloWorldContract.getGreeting.call().then(console.log)
```

![GetGreeting](img/GetGreeting.png)

Now let's change the greeting and get it again.

```javascript
helloWorldContract.setGreeting("Hola mundo inteligente!").then(console.log)
helloWorldContract.getGreeting.call().then(console.log)
```
![SetAndGetGreeting](img/SetAndGetGreeting.png)

Great! :) 
[Next module](Module-5-–-Smart-contract-on-RSK-(50-minutes)) consists on deploying the same contract but on a **RSK node**.
