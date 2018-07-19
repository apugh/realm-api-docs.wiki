## Registration
><i>A</i> [<b>``Credentials``</b>](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials) <i>that will provide access to Realm API.</i><br/>The process of obtaining [<b>``Credentials``</b>](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials) should be a one-time activity.

If you don't already have a devId and authKey, [<b>click here</b>](https://fs12.formsite.com/HiRez/form48/secure_index.html "Register to become developer") to become developer.

If your application is accepted, you will receive an e-mail from Hi-Rez Studios containing your personal [<b>``Credentials``</b>](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials) within a few days.

***
## Credentials
><i>To access the API you'll need your own set of Credentials which consist of a Developer ID (devId) and an Authentication Key (authKey).</i>


Here are the Credentials for a sample account:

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

Use your personal Credentials to access the API via a <i>Representational State Transfer</i> (<b>REST</b>) Web Service hosted at [http://api.realmroyale.com](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#platform-endpoint-base-urls).

<i>**NOTE**</i>: The same devId and authKey combination should work for SmiteAPI, PaladinsAPI and RealmAPI, across all supported platforms. Do not request a new, If you already have a Credentials.
***

## Sessions
><i>To begin using the API, you will first need to establish a valid Session.</i>

To do so you will start a Session (via the [``CreateSession``](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#create-session) method) and receive a <i>``session_id``</i>. Sessions are used for authentication, security, monitoring, and throttling.

Once you obtain a <i>``Session``</i>, you will pass it to other methods for authentication.
Each session only lasts for 15 minutes and must be recreated afterward.

More details regarding Session creation are provided later in this document.
***
## Signature
><i>A MD5 hash of (devID + method + authKey + timestamp)</i>

Actually the authKey isn't passed directly, but instead embedded and hashed in another parameter (signature).

It's a combination of devID, authKey, method (without the response format), and the [``Timestamp``](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp).

string: {devid}{method}{authKey}{timestamp} - converted to MD5 - for example strings will be like: 1004createsession23DF3C7E9BD14D84BF892AD206B6755C20170804143735 -> MD5 -> cbda2611f11b4e229ea1db6838de0ac5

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
public string generateSignature (string devId, string method, string authKey, string timestamp) {
	return GetMD5Hash (devKey + method + authKey + timestamp);
}
var signature = generateSignature ("1004", "createsession", "23DF3C7E9BD14D84BF892AD206B6755C", getTimeStamp ());
```

##### Java Sample:
```java
private static String generateSignature (String devId, String authKey, String method, String timestamp) {
  String templateSignature = devId + method + authKey + timestamp;
  StringBuilder signatureBuilder = new StringBuilder ();
  try {
    MessageDigest md = MessageDigest.getInstance ("MD5");
    md.update (templateSignature.getBytes ());
    byte [] bytes = md.digest ();

    for (byte b : bytes) {
      String hex = Integer.toHexString (0xff & b);
      if (hex.length () == 1) {
        signatureBuilder.append ("0");
      }
      signatureBuilder.append (hex);
    }
  } catch (NoSuchAlgorithmException e) {
    e.printStackTrace ();
  }

  return signatureBuilder.toString ();
}

public final String signature = generateSignature ("1004", "createsession", "23DF3C7E9BD14D84BF892AD206B6755C", getTimestamp ());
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
from hashlib import md5 as GetMD5Hash
def __encode__ (_input, encodeType: str = "utf-8"):
	return str (_input).encode (encodeType)
def generateSignature (devId, method, authKey, timestamp):
	return GetMD5Hash (__encode__ (devId) + __encode__ (method) + __encode__ (authKey) + __encode__ (timestamp)).hexdigest ()
signature = generateSignature (1004, 'createsession', '23DF3C7E9BD14D84BF892AD206B6755C', getTimeStamp ());
```
***
## Timestamp
><i>The current UTC time (GMT +0) formatted to '``YYYYMMDDHHmmss``'.</i><br/>Will be like 20170804143735 - for 08.04.2017 2:37:35 PM (UTC)

##### C# Sample:
```csharp
public static string getTimeStamp (string format = "yyyyMMddHHmmss") {
	return System.DateTime.UtcNow.ToString (format); 
}
var timestamp = getTimeStamp ();
```

##### Java Sample:
```java
private static String getTimestamp () {
  SimpleDateFormat sdf = new SimpleDateFormat ("yyyyMMddHHmmss");
  sdf.setTimeZone (new SimpleTimeZone (SimpleTimeZone.UTC_TIME, "UTC"));
  return sdf.format (new Date ());
}

public final String timestamp = getTimestamp ();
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

# Calling API Methods
><i>BaseURLEndpoint/MethodPattern[ResponseFormat]/Params</i><br/>The url format for calling a method from the api

<table>
	<tr>
		<th>Name</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>BaseURLEndpoint</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#platform-endpoint-base-urls" title="Endpoint">Endpoint</a> that you want to use</td>
		<td>http://api.realmroyale.com/realmapi.svc</td>
	</tr>
	<tr>
		<td><a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#connectivity" title="MethodPattern">MethodPattern</a></td>
		<td>The pattern for the method above, where [ResponseFormat] is replaced by the formatting that you want returned (either JSON or XML).</td>
		<td>/CreateSessionJSON</td>
	</tr>
	<tr>
		<td>Params</td>
		<td>The method params</td>
		<td>/{devID}/{signature}/{timestamp}</td>
	</tr>
</table>

##### URI example: http://api.realmroyale.com/realmapi.svc/CreateSessionJSON/{devID}/{signature}/{timestamp}

***

## Ret_msg
>Except when using the [``CreateSession``](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#create-session) method, the ret_msg will not be null when you catch an error.

<table>
	<tr>
		<th> Message Error </th>
		<th> Description </th>
	</tr>
	<tr>
		<td> Approved </td>
		<td> When you got a <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions" title="Session">Session</a> </td>
	</tr>
	<tr>
		<td> Daily request limit reached </td>
		<td>  </td>
	</tr>
	<tr>
		<td> Error while comparing Server and Client timestamp </td>
		<td>  </td>
	</tr>
	<tr>
		<td> Exception - Timestamp </td>
		<td>  </td>
	</tr>
	<tr>
		<td> Exception - Timestamp Your signature: {signature} Your timestamp: {timestamp} Your session ID: {session_id} </td>
		<td>  </td>
	</tr>
	<tr>
		<td> Exception while validating developer access.Invalid signature. </td>
		<td> You've submit a wrong devID and/or authKey </td>
	</tr>
	<tr>
		<td> Failed to validate DeveloperId </td>
		<td>  </td>
	</tr>
	<tr>
		<td> Invalid date format </td>
		<td>  </td>
	</tr>
	<tr>
		<td> Invalid session id. </td>
		<td> You've an invalid or "died" <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions" title="Session">Session</a> </td>
	</tr>
	<tr>
		<td> Invalid signature </td>
		<td>  </td>
	</tr>
	<tr>
		<td> Maximum number of active sessions reached </td>
		<td> You've 25 <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions" title="Session">Sessions</a> active actually </td>
	</tr>
	<tr>
		<td> No Match Details:{match_id} </td>
		<td>  </td>
	</tr>
	<tr>
		<td> Unauthorized Developer Id </td>
		<td>  </td>
	</tr>
</table>
Or if the ret_msg is containing: dailylimit (7500 requests reached) / 404
""
