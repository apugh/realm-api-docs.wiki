## Registration
To register to become developer, go [here](https://fs12.formsite.com/HiRez/form48/secure_index.html) to register.

If your application is accepted you will receive custom credentials to access the API.
***
## Credentials
><i>To access the API you'll need your own set of credentials which consist of a developer id (devId) and an authentication key (authKey). The process of [obtaining credentials](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#registration) should be a one-time activity.</i>


Here are the credentials for a sample account:

<table>
	<tr>
		<th> DevId </th>
		<th> AuthKey </th>
	</tr>
	<tr>
		<td> 1004 </td>
		<td> 23DF3C7E9BD14D84BF892AD206B6755C </td>
	</tr>
</table>

Use your personal credentials to access the api via a <i>Representational State Transfer</i> (<b>REST</b>) web service hosted at http://api.realmroyale.com.

Note that the same DevId/AuthKey combination should work for SmiteAPI, PaladinsAPI and RealmRoyaleAPI, across all supported platforms.
***
## Calling API Methods
><i>BaseURLEndpoint/MethodPattern[ResponseFormat]/Params</i><br/>The url format for calling a method from the api

<table>
	<tr>
		<th> Name </th>
		<th> Description </th>
		<th> Example </th>
	</tr>
	<tr>
		<td> BaseURLEndpoint </td>
		<td> The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#platform-endpoint-base-urls" title="Endpoint">Endpoint</a> that you want to use </td>
		<td> http://api.realmroyale.com/realmapi.svc </td>
	</tr>
	<tr>
		<td> <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters" title="MethodPattern">MethodPattern</a> </td>
		<td> The pattern for the method above, where [ResponseFormat] is replaced by the formatting that you want returned (either JSON or XML). </td>
		<td> /CreateSessionJSON </td>
	</tr>
	<tr>
		<td> Params </td>
		<td> The method params </td>
		<td> /{devID}/{signature}/{timestamp} </td>
	</tr>
</table>

##### URI example: http://api.realmroyale.com/realmapi.svc/CreateSessionJSON/{devID}/{signature}/{timestamp}
***
## Sessions
><i>To begin using the API, you will first need to establish a valid Session.</i>

To do so you will start a session (via the [``CreateSession``](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#create-session) method) and receive a <i>``Session``</i>. Sessions are used for authentication, security, monitoring, and throttling.

Once you obtain a <i>``Session``</i>, you will pass it to other methods for authentication.

Each session only lasts for 15 minutes and must be recreated afterward.
***
## Signature
><i>A MD5 hash of (devID + method + authKey + timestamp)</i>

Actually the authKey isn't passed directly, but instead embedded and hashed in another parameter (signature).

It's a combination of devID, authKey, method (without the response format), and the [``Timestamp``](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp).

##### C# Sample:
```csharp
private static string GetMD5Hash (string input) {
	using (var md5 = System.Security.Cryptography.MD5.Create ()) {
		var bytes = md5.ComputeHash (System.Text.Encoding.UTF8.GetBytes (input));
		var stringBuilder = new System.Text.StringBuilder ();
		foreach (byte b in bytes)
			stringBuilder.Append (b.ToString ("x2").ToLower ());
		return stringBuilder.ToString ();
	}
}
public string generateSignature (devId, method, authKey, timestamp) {
	return GetMD5Hash (devKey + method + authKey + timestamp);
}
var signature = generateSignature (1004, 'createsession', '23DF3C7E9BD14D84BF892AD206B6755C', getTimeStamp ());
```

##### Javascript Sample:
```js
const md5 = require ('md5');
function generateSignature (devId, method, authKey, timestamp) {
	return md5 (`${devId}${method}${apiKey}${timestamp}`);
}
var signature = generateSignature (1004, 'createsession', '23DF3C7E9BD14D84BF892AD206B6755C', getTimeStamp ());
```

##### Python Sample:
```python
from hashlib import md5 as getMD5Hash
def __encode__ (_input, encodeType: str = "utf-8"):
	return str (_input).encode (encodeType)
def generateSignature (devId, method, authKey, timestamp):
	return getMD5Hash (__encode__ (devId) + __encode__ (method) + __encode__ (authKey) + __encode__ (timestamp)).hexdigest ()
signature = generateSignature (1004, 'createsession', '23DF3C7E9BD14D84BF892AD206B6755C', getTimeStamp ());
```
***
## Timestamp
><i>The current UTC timestamp formatted to '``YYYYMMDDHHmmss``'.</i>

##### C# Sample:
```csharp
public static string getTimeStamp (string format = "yyyyMMddHHmmss") {
	return System.DateTime.UtcNow.ToString (format); 
}
var timestamp = getTimeStamp ();
```

##### Javascript Sample:
```js
const moment = require ('moment');
function getTimeStamp () {
	return moment.utc ().format ('YYYYMMDDHHmmss');
}
var timestamp = getTimeStamp ();
```

##### Python Sample:
```Python
def getTimeStamp (format = "%Y%m%d%H%M%S"):
	from datetime import datetime
	return datetime.utcnow ().strftime (format)
timeStamp = getTimeStamp ()
```
***
## API Access Limits
To throttle API Developer access various limits have been setup to prevent over use of the API (either intentional, more likely unintentional “over use”).

Here are the default initial limitations for API Developers:
<table>
	<tr>
		<th> Concurrent Sessions </th>
		<th> Daily Sessions </th>
		<th> Session Time </th>
		<th> Daily Request </th>
	</tr>
	<tr>
		<td> 50 </td>
		<td> 500 </td>
		<td> 15 minutes </td>
		<td> 7500 </td>
	</tr>
</table>

***

## Platform Endpoint Base URLs
To retrieve all information from the Realm Royale API, you will need to append all requests to the Realm Royale API endpoint, and all requests must begin with the method you're wanting to access concatenated with the response type you're wanting.
   
<table>
	<tr>
		<th> PC </th>
		<th> PS4 </th>
		<th> XBOX </th>
	</tr>
	<tr>
		<td> http://api.realmroyale.com/realmapi.svc </td>
		<td> No yet </td>
		<td> No yet </td>
	</tr>
</table>

***

## Classes IDs

<table>
	<tr>
		<th> ID </th>
		<th> Class Name </th>
		<th> Description </th>
		<th> Image </th>
	</tr>
	<tr>
		<td> 2285 </td>
		<td> Warrior </td>
		<td> Male Tank </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/c/c4/Icon_Class_Warrior.png"></img> </td>
	</tr>
	<tr>
		<td> 2493 </td>
		<td> Hunter </td>
		<td> Female Damage </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/7/7e/Icon_Class_Hunter.png"></img> </td>
	</tr>
	<tr>
		<td> 2494 </td>
		<td> Mage </td>
		<td> Female Support </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/0/07/Icon_Class_Mage.png"></img></td>
	</tr>
	<tr>
		<td> 2495 </td>
		<td> Engineer </td>
		<td> Male Utility </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/9/96/Icon_Class_Engineer.png"></img> </td>
	</tr>
	<tr>
		<td> 2496 </td>
		<td> Assassin </td>
		<td> Male Flank </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/0/00/Icon_Class_Assassin.png"></img> </td>
	</tr>
</table>

***

## Queue IDs

<table>
	<tr>
		<th> ID </th>
		<th> Name </th>
		<th> In-game name </th>
	</tr>
	<tr>
		<td> 474 </td>
		<td> Solo </td>
		<td> LIVE Solo </td>
	</tr>
	<tr>
		<td> 475 </td>
		<td> Duo </td>
		<td> LIVE Duo </td>
	</tr>
	<tr>
		<td> 476 </td>
		<td> Quad </td>
		<td> LIVE Quad </td>
	</tr>
</table>

***

## Ranking Criteria

<table>
	<tr>
		<th> ID </th>
		<th> Description </th>
	</tr>
	<tr>
		<td> 1 </td>
		<td> Team Wins </td>
	</tr>
	<tr>
		<td> 2 </td>
		<td> Team Average Placement (shown below) </td>
	</tr>
	<tr>
		<td> 3 </td>
		<td> Individual Average Kills </td>
	</tr>
	<tr>
		<td> 4 </td>
		<td> Winrate </td>
	</tr>
</table>

***

## Player Status

<table>
	<tr>
		<th> ID </th>
		<th> Description </th>
	</tr>
	<tr>
		<td> 0 </td>
		<td> Offline </td>
	</tr>
	<tr>
		<td> 1 </td>
		<td> In Lobby (basically anywhere except god selection or in game) </td>
	</tr>
	<tr>
		<td> 2 </td>
		<td> god Selection (player has accepted match and is selecting god before start of game) </td>
	</tr>
	<tr>
		<td> 3 </td>
		<td> In Game (match has started) </td>
	</tr>
	<tr>
		<td> 4 </td>
		<td> Online (player is logged in, but may be blocking broadcast of player state) </td>
	</tr>
	<tr>
		<td> 5 </td>
		<td> Unknown (player not found) </td>
	</tr>
</table>