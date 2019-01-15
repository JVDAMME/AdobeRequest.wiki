# Guide to use AdobeRequest

## Installation

use a simple script include or require the file as you see fit

## Usage

The library can be used in an instance based way.

**Some variables are mandatory in the data argument:**

_Add the key `visitorid` with an appropriate value as Adobe needs this value, if unspecified the library will generate one__

The preferred way to use the library is to create an instance and reuse this instance to generate all requests.
This allows you to specify the settings once and set some persistent data or access other methods to generate only querystrings or the main url.

1. Define the settings
```javascript
var options = {
	reportserver:’your report server’,
	reportnamespace:’your namespace’,
	reportorgid:’your code@AdobeOrg’,//keep the casing as defined
        reportsuite:’reportsuitetosenddatato’,//the suite
};
```
2. Create your instance
```javascript
var request = new AdobeRequest(options);
```

3. Define the data that needs to be send
```javascript
var data = {
        visitorid:'12345',
	appid:'myapp 1.1',
	osversion:'Google',
	pagename:'hello intent',
	'app.intent':'say hello',//namespacing can be used as dot delimited string for the key
	myapp:{
	variable:'value'//namespacing also supports normal object style, use what suits you best
      }
};
```

4. Execute the methods to get the needed result

```javascript
request.getUrl(data)

request.getQS(data)

request.getBaseUrl(data)

request.persist(data) // this will store the data and will be merged with the data of subsequent method calls 
```
**_Enjoy!_**

**Disclaimer**

> This code is provided AS-IS and critters might be lurking in the dark