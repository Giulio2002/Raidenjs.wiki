# Welcome to the raiden-js documentation
## Table of contents
* [Channel](#Channel)
    * [getChannels](#getChannels)
    * [getChannel](#getChannel)
    * [getChannelsForToken](#getChannelsFor)
    * [getPartners](#getPartners)
    * [openChannel](#openChannel)
    * [closeChannel](#closeChannel)
    * [deposit](#deposit)
* [Token](#Token)
    * [newTokenNetwork](#newTokenNetwork)
    * [getRegisteredTokens](#getRegisteredTokens)
    * [getJoinedTokenNetworks](#getJoinedTokenNetworks)
    * [joinTokenNetwork](#joinTokenNetwork)
    * [leaveTokenNetwork](#leaveTokenNetwork)
    * [initPayment](#initPayment)
* [Blockchain](#Blockchain)
    * [getTokenNetworksCreationEvents](#getTokenNetworksCreationEvents)
    * [getTokenNetworkEvents](#getTokenNetworkEvents)
    * [getPaymentEventHistory](#getPaymentEventHistory)
* [Misc](#Misc)
    * [url](#url)
    * [setProvider](#setProvider)
    * [isConnected](#isConnected)
    * [address](#address)
    * [getInternalEvents](#getInternalEvents)
## Channel
all the possible interaction with channels in the raiden node
### getChannels
query All the usettled channels of the node address
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
let channel = raiden.channel.getChannels();
console.log(channel);
```
Asyncronous alternative:
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.channel.getChannelsAsync((value, error) => {
	if(error) throw error.toString()
	console.log(value)
})
```
### getChannel
Query information about one of node address channels. The channel is specified by the address of the token and the partner’s address.
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
let channel = raiden.channel.getChannel("0xc778417E063141139Fce010982780140Aa0cD5Ab", "YOUR PARTNER")
console.log(channel);
```
Asyncronous alternative:
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.channel.getChannelAsync("0xc778417E063141139Fce010982780140Aa0cD5Ab", "YOUR PARTNER" , (value, error) => {
	if(error) throw error.toString()
	console.log(value)
})

```
### getChannelsFor
Get a list of all unsettled channels for the given token address.
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
let channels = raiden.channel.getChannelsForToken("0xc778417E063141139Fce010982780140Aa0cD5Ab")
console.log(channels);
```
Asyncronous alternative
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.channel.getChannelsForTokenAsync("0xc778417E063141139Fce010982780140Aa0cD5Ab", (value, error) => {
	if(error) throw error.toString()
	console.log(value)
})
```
### getPartners
Returns a list of all partners with whom you have non-settled channels for a certain token.
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
let partners = raiden.channel.getPartners("0xc778417E063141139Fce010982780140Aa0cD5Ab")
console.log(partners);
```

Asyncronous alternative
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.channel.getPartnersAsync("0xc778417E063141139Fce010982780140Aa0cD5Ab", (value, error) => {
	if(error) throw error.toString()
	console.log(value)
})
```

### openChannel
Open a new channel.

**Note: this method takes 1.30 minute for be executed, so be patient, it doesn't exist a syncronous version of this method, and it won't never be implemented**
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.channel.openChannel("0x61C808D82A3Ac53231750daDc13c777b59310bD9","0xc778417E063141139Fce010982780140Aa0cD5Ab",5000000, 500 , (value, error) => {
	if(error) throw error
	console.log(value)
})
```

### closeChannel
Ask to close the Channel, both the node and the partner must agree in closing the Channel in order to close it

**Note: this method takes 10 seconds to be executed so be patient, it doesn't exist a syncronous version of this method, and it won't never be implemented**
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.channel.closeChannel("0xc778417E063141139Fce010982780140Aa0cD5Ab", "0x61C808D82A3Ac53231750daDc13c777b59310bD9", (value, error) => {
	if(error) throw error
	console.log(value)
})
```
### deposit
Increase the deposit of one of your channels.

**Note: it doesn't exist a syncronous version of this method, and it won't never be implemented**
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.channel.deposit("0xc778417E063141139Fce010982780140Aa0cD5Ab", "0x61C808D82A3Ac53231750daDc13c777b59310bD9", 5000, (value, error) => {
	if(error) throw error
	console.log(value)
})
```
## Token
this section contains all the possible interaction with token networks in the raiden node
### newTokenNetwork
Registers a token. If a token is not registered yet (i.e.: A token network for that token does not exist in the registry), we need to register it by deploying a token network contract for that token.
**Note: For the Raiden Red Eyes release, it will not be possible to register more than one token, due to security reasons in order to minimise possible loss of funds in the case of bugs. The one token that will be registered is W-ETH.**
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
let token_network = raiden.token.newTokenNetwork("0x49ca7c2dabc2112a3d3b703493904fa96b67eec6")
console.log(token_network);
```
Asyncronous alternative:
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.token.newTokenNetworkAsync("0xc778417E063141139Fce010982780140Aa0cD5Ab", (value, error) => {
	if(error) throw error.toString()
	console.log(value)
})
```
### getRegisteredTokens
Returns a list of addresses of all registered tokens.
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
let tokens = raiden.token.getRegisteredTokens()
console.log(tokens);
```
Asyncronous alternative:
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.token.getRegisteredTokensAsync((value, error) => {
	if(error) throw error.toString()
	console.log(value)
})
```
### getJoinedTokenNetworks
The method will return a JSON object where each key is a token address for which you have opened channels.
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
console.log(raiden.token.getJoinedTokenNetworks());
```
Asyncronous alternative:
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.token.getJoinedTokenNetworksAsync((value, error) => {
	if(error) throw error
	console.log(value)
})
```
### joinTokenNetwork
Automatically join a token network. The request will only return once all blockchain calls for opening and/or depositing to a channel have completed.
**note: the first argument for this function is the amount of funding you want to put into the network. it doesn't exist a syncronous version of this method, and it won't never be implemented**
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.token.joinTokenNetwork("0xc778417E063141139Fce010982780140Aa0cD5Ab", 500,(value, error) => {
	if(error) throw error.toString()
	console.log(value)
})
```
### leaveTokenNetwork
Leave a token network. The request will only return once all blockchain calls for closing/settling a channel have completed.
**Note: this request have a maximun timeout of 90 seconds. it doesn't exist a syncronous version of this method, and it won't never be implemented**
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.token.leaveTokenNetwork("0xc778417E063141139Fce010982780140Aa0cD5Ab", (value, error) => {
	if(error) throw error.toString()
	console.log(value)
})
```
### initPayment 
Initiate a payment.

The request will only return once the payment either succeeded or failed. A payment can fail due to the expiration of a lock, the target being offline, channels on the path to the target not having enough settle time  in order to allow the payment to be propagated safely, not enough funds etc.
**Note: this request have a maximun timeout of 90 seconds. it doesn't exist a syncronous version of this method, and it won't never be implemented**
```js
const Raiden = require('raiden-js')
const tx = {
	to: "0x61C808D82A3Ac53231750daDc13c777b59310bD9",
	value: 500,
	token: "0xc778417E063141139Fce010982780140Aa0cD5Ab",
}
let raiden = new Raiden("http://localhost:5001")
raiden.token.initPayment(tx , (value, error) => {
	if(error) throw error.toString()
	console.log(value)
})
```
## Blockchain
### getTokenNetworksCreationEvents

```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
let events = raiden.events.getTokenNetworksCreationEvents()
console.log(events);
```
Asyncronous alternatives
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.events.getTokenNetworksCreationEventsAsync((value, error) => {
	if(error) throw error.toString()
	console.log(value)
})
```
### getTokenNetworkEvents
Get Every Blockchain events related to a specific Token Network.
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
// You can also specify a partner in the second argument if you want a more accurate research
let events = raiden.events.getTokenNetworkEvents("0xc778417E063141139Fce010982780140Aa0cD5Ab")
console.log(events);
``` 
### getPaymentEventHistory
Query the payment history. This includes successful (EventPaymentSentSuccess) and failed (EventPaymentSentFailed) sent payments as well as received payments (EventPaymentReceivedSuccess). 
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
console.log(raiden.events.getPaymentEventHistory("0xc778417E063141139Fce010982780140Aa0cD5Ab", "0x61C808D82A3Ac53231750daDc13c777b59310bD9"))
```
## Misc
### Url
it's the url of the raiden node
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
console.log(raiden.url());
```
### setProvider
Change provider url.

```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
raiden.setProvider("http://localhost:9090")
console.log(raiden.url());
```
### isConnected
return whether a connection can be established with the raiden node
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
console.log(raiden.isConnected());

```

### address
it contains the address node, it's null if the a connection with the node cannot be established.
```js
const Raiden = require('raiden-js')

let raiden = new Raiden("http://localhost:5001")
console.log(raiden.address);

```
### getInternalEvents
Query for Raiden internal node events.
```js
const Raiden = require('../index.js')

let raiden = new Raiden("http://localhost:5001")
console.log(raiden.events.getInternalEvents())
```
