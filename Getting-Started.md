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

### Parameters

***
#### Classes IDs
> There are multiple Classes in Realm Royale. Each one has its own unique abilities and fighting style.<br/><br/>Each class has a unique passive bonus, movement ability, and 4 special abilities.<br/>Additionally each class can craft a unique weapon at the forge.

There are currently 5 playable classes: 
<table>
	<tr>
		<th> ID </th>
		<th> Name </th>
		<th> In-Game Name </th>
		<th> Image </th>
	</tr>
	<tr>
		<td> 2285 </td>
		<td> Male Tank </td>
		<td> Warrior </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/c/c4/Icon_Class_Warrior.png"/> </td>
	</tr>
	<tr>
		<td> 2493 </td>
		<td> Female Damage </td>
		<td> Hunter </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/7/7e/Icon_Class_Hunter.png"/> </td>
	</tr>
	<tr>
		<td> 2494 </td>
		<td> Female Support </td>
		<td> Mage </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/0/07/Icon_Class_Mage.png"/></td>
	</tr>
	<tr>
		<td> 2495 </td>
		<td> Male Utility </td>
		<td> Engineer </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/9/96/Icon_Class_Engineer.png"/> </td>
	</tr>
	<tr>
		<td> 2496 </td>
		<td> Male Flank </td>
		<td> Assassin </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/0/00/Icon_Class_Assassin.png"/> </td>
	</tr>
</table>

***

#### Queue IDs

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

#### Ranking Criteria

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

#### Player Status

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

***

#### Rank tiers & divisions
> Ranking is based on the player's placement in their top 50 matches (even if they haven't played 50 matches, they will still receive a rank based on the placement in all of the current matches).<br/><br/>Players can only work their way up the ranks by placing higher and higher in matches, and can't fall over time.<br/>Once a player has reached 50 wins, the game will also track the total number of eliminations they have made within those top 50 games.<br/><br/>Each queue (solo, duo and squad) has its own separate ranking. 

##### Tiers
> Ranked has several tiers that players can be placed in, from Bronze to Grandmaster. Players without a tier will be set as Unranked.
<table>
	<tr>
		<td> ID </td>
		<td> Name </td>
		<td> Image </td>
	</tr>
	<tr>
		<td> 0 </td>
		<td> Unranked </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/8/8e/RankIcon_Qualifying.png/128px-RankIcon_Qualifying.png"/> </td>
	</tr>
	<tr>
		<td> 1-5 </td>
		<td> Bronze </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/6/6e/RankIcon_Bronze_1.png/128px-RankIcon_Bronze_1.png"/> </td>
	</tr>
	<tr>
		<td> 6-10 </td>
		<td> Silver </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/1/17/RankIcon_Silver_1.png/128px-RankIcon_Silver_1.png"/> </td>
	</tr>
	<tr>
		<td> 11-15 </td>
		<td> Gold </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/e/ed/RankIcon_Gold_1.png/128px-RankIcon_Gold_1.png"/> </td>
	</tr>
	<tr>
		<td> 15-20 </td>
		<td> Platinum </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/c/c3/RankIcon_Platinum_1.png/128px-RankIcon_Platinum_1.png"/> </td>
	</tr>
	<tr>
		<td> 20-25 </td>
		<td> Diamond </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/f/f1/RankIcon_Diamond_1.png/128px-RankIcon_Diamond_1.png"/> </td>
	</tr>
	<tr>
		<td> 26 </td>
		<td> Master </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/9/9c/RankIcon_Master.png/128px-RankIcon_Master.png"/> </td>
	</tr>
	<tr>
		<td> 27 </td>
		<td> Grandmaster </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/8/86/RankIcon_Grandmaster.png/128px-RankIcon_Grandmaster.png"/> </td>
	</tr>
</table>

##### Divisions
>Each tier except for Master and Grandmaster is divided in 5 divisions.

<table>
	<tr>
		<th> ID </th>
		<th> Name </th>
		<th> Image </th>
	</tr>
	<tr>
		<td> 1 </td>
		<td> Bronze V </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/d/d0/RankIcon_Bronze_5.png/128px-RankIcon_Bronze_5.png"/> </td>
	</tr>
	<tr>
		<td> 2 </td>
		<td> Bronze IV </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/d/d2/RankIcon_Bronze_4.png/128px-RankIcon_Bronze_4.png"/> </td>
	</tr>
	<tr>
		<td> 3 </td>
		<td> Bronze III </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/5/55/RankIcon_Bronze_3.png/128px-RankIcon_Bronze_3.png"/> </td>
	</tr>
	<tr>
		<td> 4 </td>
		<td> Bronze II </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/5/5b/RankIcon_Bronze_2.png/128px-RankIcon_Bronze_2.png"/> </td>
	</tr>
	<tr>
		<td> 5 </td>
		<td> Bronze I </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/6/6e/RankIcon_Bronze_1.png/128px-RankIcon_Bronze_1.png"/> </td>
	</tr>
	<tr>
		<td> 6 </td>
		<td> Silver V </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/1/1c/RankIcon_Silver_5.png/128px-RankIcon_Silver_5.png"/> </td>
	</tr>
	<tr>
		<td> 7 </td>
		<td> Silver IV </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/1/13/RankIcon_Silver_4.png/128px-RankIcon_Silver_4.png"/> </td>
	</tr>
	<tr>
		<td> 8 </td>
		<td> Silver III </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/9/95/RankIcon_Silver_3.png/128px-RankIcon_Silver_3.png"/> </td>
	</tr>
	<tr>
		<td> 9 </td>
		<td> Silver II </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/7/77/RankIcon_Silver_2.png/128px-RankIcon_Silver_2.png"/> </td>
	</tr>
	<tr>
		<td> 10 </td>
		<td> Silver I </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/1/17/RankIcon_Silver_1.png/128px-RankIcon_Silver_1.png"/> </td>
	</tr>
	<tr>
		<td> 11 </td>
		<td> Gold V </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/4/48/RankIcon_Gold_5.png/128px-RankIcon_Gold_5.png"/> </td>
	</tr>
	<tr>
		<td> 12 </td>
		<td> Gold IV </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/6/6d/RankIcon_Gold_4.png/128px-RankIcon_Gold_4.png"/> </td>
	</tr>
	<tr>
		<td> 13 </td>
		<td> Gold III </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/1/12/RankIcon_Gold_3.png/128px-RankIcon_Gold_3.png"/> </td>
	</tr>
	<tr>
		<td> 14 </td>
		<td> Gold II </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/2/21/RankIcon_Gold_2.png/128px-RankIcon_Gold_2.png"/> </td>
	</tr>
	<tr>
		<td> 15 </td>
		<td> Gold I </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/e/ed/RankIcon_Gold_1.png/128px-RankIcon_Gold_1.png"/> </td>
	</tr>
	<tr>
		<td> 16 </td>
		<td> Platinum V </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/0/05/RankIcon_Platinum_5.png/128px-RankIcon_Platinum_5.png"/> </td>
	</tr>
	<tr>
		<td> 17 </td>
		<td> Platinum IV </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/e/e1/RankIcon_Platinum_4.png/128px-RankIcon_Platinum_4.png"/> </td>
	</tr>
	<tr>
		<td> 18 </td>
		<td> Platinum III </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/3/3c/RankIcon_Platinum_3.png/128px-RankIcon_Platinum_3.png"/> </td>
	</tr>
	<tr>
		<td> 19 </td>
		<td> Platinum II </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/9/9a/RankIcon_Platinum_2.png/128px-RankIcon_Platinum_2.png"/> </td>
	</tr>
	<tr>
		<td> 20 </td>
		<td> Platinum I </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/c/c3/RankIcon_Platinum_1.png/128px-RankIcon_Platinum_1.png"/> </td>
	</tr>
	<tr>
		<td> 21 </td>
		<td> Diamond V </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/0/03/RankIcon_Diamond_5.png/128px-RankIcon_Diamond_5.png"/> </td>
	</tr>
	<tr>
		<td> 22 </td>
		<td> Diamond IV </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/8/8a/RankIcon_Diamond_4.png/128px-RankIcon_Diamond_4.png"/> </td>
	</tr>
	<tr>
		<td> 23 </td>
		<td> Diamond III </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/8/84/RankIcon_Diamond_3.png/128px-RankIcon_Diamond_3.png"/> </td>
	</tr>
	<tr>
		<td> 24 </td>
		<td> Diamond II </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/4/4d/RankIcon_Diamond_2.png/128px-RankIcon_Diamond_2.png"/> </td>
	</tr>
	<tr>
		<td> 25 </td>
		<td> Diamond I </td>
		<td> <img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/thumb/f/f1/RankIcon_Diamond_1.png/128px-RankIcon_Diamond_1.png"/> </td>
	</tr>
</table>