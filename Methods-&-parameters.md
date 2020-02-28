# Connectivity

## Create Session
><i>/**CreateSession**[ResponseFormat]/{devID}/{signature}/{timestamp}</i><br/>A required step to Authenticate the developerId/signature for further API use.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“CreateSession”</b> method</td>
		<td>de9a8114c56e02abd057a0f2d9671b7d</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
</table>

The [``Session``](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions) is contained in an element called “<i>``session_id``</i>”. This parameter is needed to call the other methods.

<br/><br/>
**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/CreateSessionJSON/1004/de9a8114c56e02abd057a0f2d9671b7d/20180628012612

**Response**: JSON
``` json
{
	"ret_msg": "Approved",
	"session_id": "1465AFCA32DBDB800CEF8C72F296C52C",
	"timestamp": "6\/28\/2018 1:26:12 AM"
}
```

**Requesting XML**: http://api.realmroyale.com/realmapi.svc/CreateSessionXML/1004/de9a8114c56e02abd057a0f2d9671b7d/20180628012612


**Response**: XML
``` XML
<Session xmlns="http://schemas.datacontract.org/2004/07/RealmApi" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
	<ret_msg>Approved</ret_msg>
	<session_id>1465AFCA32DBDB800CEF8C72F296C52C</session_id>
	<timestamp>6/28/2018 1:26:12 AM</timestamp>
</Session>
```
***

## Get Hi-Rez Server Status
><i>/**GetHiRezServerStatus**[ResponseFormat]/{devID}/{signature}/{session}/{timestamp}</i><br/>Returns UP/DOWN status for the primary game/platform environments.<br/><br/>DATA IS CACHED ONCE A MINUTE.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetHiRezServerStatus”</b> method</td>
		<td>f44fe20c2678a76d0eb861b071cacc2f</td>
	</tr>
	<tr>
		<td>session</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
</table>

<br/><br/>
**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetHiRezServerStatusJSON/1004/f44fe20c2678a76d0eb861b071cacc2f/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612

**Response**: JSON
``` json
{
	"entry_datetime": "2018-06-28 01:26:12.315",
	"status": "UP",
	"version": "0.4.232.2",
	"ret_msg": null
}
```
***
## Ping
><i>/**Ping**[ResponseFormat]</i><br/>A quick way of validating availabiltiy of the Realm Royale API.
<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
</table>
<br/><br/>

**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/PingJSON

**Response**: TEXT PLAIN
````
RealmAPI (ver 1.0.0.0) [PATCH - 0.4.232.2] - Ping successful. Server Date:6/28/2018 1:26:12 AM
````
***
## Test Session
><i>/**TestSession**[ResponseFormat]/{devId}/{signature}/{session_id}/{timestamp}</i><br/>A means of validating that a session is established.
<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“TestSession”</b> method</td>
		<td>776593aeca54002ea815a1b6ea4c7c7e</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
</table>
<br/><br/>

**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/TestSessionJSON/1004/776593aeca54002ea815a1b6ea4c7c7e/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612

**Response**: TEXT PLAIN
````
This was a successful test with the following parameters added: developer: 1004 time: 6/28/2018 1:26:12 AM signature: 776593aeca54002ea815a1b6ea4c7c7e session: 1465AFCA32DBDB800CEF8C72F296C52C
````
***
# General Information

### Get Data Used
><i>/**GetDataUsed**[ResponseFormat]/{devID}/{signature}/{session_Id}/{timestamp}</i><br/>Returns API Developer daily usage limits and the current status against those limits.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetDataUsed”</b> method</td>
		<td>373607841571123d501d6febfb43d5e7</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
</table>

<br/><br/>
**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetDataUsedJSON/1004/373607841571123d501d6febfb43d5e7/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612


**Response**: JSON
``` json
{
	"Active_Sessions": 9,
	"Concurrent_Sessions": 50,
	"Request_Limit_Daily": 7500,
	"Session_Cap": 500,
	"Session_Time_Limit": 15,
	"Total_Requests_Today": 51,
	"Total_Sessions_Today": 29,
	"ret_msg": null
}
```
***

## Get Leaderboard
><i>/**GetLeaderboard**[ResponseFormat]/{devId}/{signature}/{session_id}/{timestamp}/{queue_id}/{ranking_criteria}</i><br/>Returns leaderboard information for a particular queue.<br/><br/>DON'T SPAM THE CALLS!<br/>EXPECT THIS DATA TO BE CACHED ON AN HOURLY BASIS BECAUSE THE QUERY TO ACQUIRE THE DATA WILL BE EXPENSIVE

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetLeaderboard”</b> method</td>
		<td>ed37a2923b453df1d90f3c3b821da12d</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
	<tr>
		<td>queue_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#queue" title="Queue ID">Queue ID</a></td>
		<td>476</td>
	</tr>
	<tr>
		<td>ranking_criteria</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#ranking-criteria" title="Ranking Criteria">Ranking Criteria</a></td>
		<td>1</td>
	</tr>
</table>


**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetLeaderboardJSON/1004/ed37a2923b453df1d90f3c3b821da12d/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/476/1

**Response**: JSON
```json
{
	"queue_id": 476,
	"queue": "Quad",
	"last_updated": "3\/18\/2018 5:14:27 PM",
	"leaderboard_details": [{
		"rank": 1,
		"player_name": "BestPlayer",
		"player_id": 1242243,
		"matches": 234,
		"team_wins": 15,
		"team_avg_placement": 5,
                "win_percentage": 0.073101
	},
	{
		"rank": 2,
		"player_name": "2ndBestPlayer",
		"player_id": 1242244,
		"matches": 423,
		"team_wins": 16,
		"team_avg_placement": 5.1,
                "win_percentage": 0.08531
	}],
}
```
***

## Get Patch Info
><i>/**GetPatchInfo**[ResponseFormat]/{devID}/{signature}/{session}/{timestamp}</i><br/>Returns information about current deployed patch.<br/><br/>CURRENTLY, THIS INFORMATION ONLY INCLUDES PATCH VERSION.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetPatchInfo”</b> method</td>
		<td>a4b47cbe1a5f9488c2ba760c50f30cf1 </td>
	</tr>
	<tr>
		<td>session</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
</table>

<br/><br/>
**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetPatchInfoJSON/1004/a4b47cbe1a5f9488c2ba760c50f30cf1/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612

**Response**: JSON
``` json
{
	"version": "0.4.232.2",
	"version_id": 262376,
	"version_code":  "OB4",
	"ret_msg": null
}
```
***

# Match Information

## Get Match Details
><i>/**GetMatchDetails**[ResponseFormat]/{devId}/{signature}/{session_id}/{timestamp}/{match_id}</i><br/>Returns end of match stats for a particular match.<br/><br/><b>INTRA-MATCH STATS AREN'T AVAILABLE</b>.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetMatchDetails”</b> method</td>
		<td>5a20182894eff801b627cfe89681f6ac</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
	<tr>
		<td>match_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#match-id" title="Match ID">Match ID</a></td>
		<td>1793874</td>
	</tr>
</table>

**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetMatchDetailsJSON/1004/5a20182894eff801b627cfe89681f6ac/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/1793874

**Response**: JSON
```json
{
	"match_id": 1793874,
	"region": "Europe",
	"queue_id": 476,
	"queue": "Quad",
	"duration_secs": 1805,
	"teams": [{
		"id": 383773,
		"placement": 1,
		"players": [{
			"name": "1stPlayer",
			"id": 3987123,
			"level": 22,
			"kills_player": 2,
			"kills_bot": 1,
			"assists": 1,
			"deaths": 1,
			"damage_player": 3361,
			"healing_player": 249.999985,
			"duration_secs": 1422,
			"damage_taken": 344,
			"killing_spree_max": 11,
			"dropped_out_flag": 0,
			"healing_player_self": 284,
			"damage_mitigated": 450,
			"class_name": "Warrior",
			"class_id": 2594,
			"damage_done_in_hand": 1231,
			"mines_wards_placed": 96,
			"earned_xp": 27100,
			"earned_tokens": 177
		}],
	}],
}
```
***
## Get Match IDs By Queue
><i>/**GetMatchIDsByQueue**[ResponseFormat]/{devId}/{signature}/{session_id}/{timestamp}/{queue_id}/{date}/{hour}</i><br/>Returns all matchID values for a queue for a particular timeframe.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetMatchIdsByQueue”</b> method</td>
		<td>f5710889f18d346e6a8924fba9866074</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
	<tr>
		<td>queue_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#queue" title="Queue ID">Queue ID</a></td>
		<td>476</td>
	</tr>
	<tr>
		<td>date</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#date" title="Date">Date</a></td>
		<td></td>
	</tr>
	<tr>
		<td>hour</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#hour" title="Hour">Hour</a></td>
		<td></td>
	</tr>
</table>

**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetMatchIDsByQueueJSON/1004/f5710889f18d346e6a8924fba9866074/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/{queue_id}/{date}/{hour}

**Response**: JSON
```json
{
	"active_flag": "n",
	"match": 1793874
}
```
***

# Player Information

## Get Player
><i>/**GetPlayer**[ResponseFormat]/{devId}/{signature}/{session_id}/{timestamp}/{playerId}/{platform}</i><br/>Returns basic player information.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetPlayer”</b> method</td>
		<td>b2dbe06013c94040b739775776c780a6</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
	<tr>
		<td>playerId</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#player" title="Player">Player</a></td>
		<td>RealmHero</td>
	</tr>
	<tr>
		<td>platform</td>
		<td>HIREZ or STEAM</td>
		<td>hirez</td>
	</tr>
</table>

<br/><br/>
**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetPlayerJSON/1004/b2dbe06013c94040b739775776c780a6/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/RealmHero/hirez

**Response**: JSON
```json
{
	"created_datetime": "3\/18\/2018 5:14:27 PM",
	"id": 123,
	"last_login_datetime": "6\/12\/2018 7:51:11 PM",
	"level": 22,
	"name": "Europe",
	"region": "Europe",
	"ret_msg": null,
	"steam_id": 76561198199559770
}
```

**Requesting XML**: http://api.realmroyale.com/realmapi.svc/GetPlayerXML/1004/b2dbe06013c94040b739775776c780a6/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/RealmHero/hirez


**Response**: XML
``` XML
<player xmlns="http://schemas.datacontract.org/2004/07/RealmApi" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
	<created_datetime>3/18/2018 5:14:27 PM</created_datetime>
	<id>123</id>
	<last_login_datetime>6/12/2018 7:51:11 PM</last_login_datetime>
	<level>22</level>
	<name>Europe</name>
	<region>Europe</region>
	<ret_msg i:nil="true"/>
	<steam_id>76561198199559770</steam_id>
</player>

```
***

## Get Player Match History
><i>/**GetPlayerMatchHistory**[ResponseFormat]/{devId}/{signature}/{session_id}/{timestamp}/{playerId}</i><br/>Returns high level data regarding matches played in the past 30 days.<br/><br/>LIMITED TO THE 50 MOST RECENT MATCHES.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetPlayerMatchHistory”</b> method</td>
		<td>0eae1e63636000af32bf350606d8f0cf</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
	<tr>
		<td>playerId</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#player" title="Player">Player</a></td>
		<td>123</td>
	</tr>
</table>

**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetPlayerMatchHistoryJSON/1004/0eae1e63636000af32bf350606d8f0cf/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/123

**Response**: JSON
```json
{
	"name": "RealmHero",
	"id": 123,
	"matches": [{
		"match_id": 526153,
		"match_datetime": "6\/14\/2018 5:14:27 PM",
		"match_duration_secs": 1243,
		"map_game": "LIVE Royale Map",
		"match_queue_name": "Duo",
		"match_queue_id": 475,
		"class_name": "Mage",
		"class_id": 2285,
		"team_id": 123828,
		"region": "Brazil",
		"gold": 0,
		"kills": 1,
		"creeps": 1,
		"assists": 0,
		"deaths": 1,
		"minutes": 8,
		"time_in_match_seconds": 513,
		"placement": 17,
		"damage": 2295,
		"damage_taken": 1949,
		"healing_player": 325,
		"healing_player_self": 308,
		"healing_bot": 0,
		"killing_spree_max": 1,
		"damage_mitigated": 1500,
		"damage_done_in_hand": 300,
		"wards_mines_placed": 94
	}]
}
```
***
## Get Player Match History After Datetime
><i>/**GetPlayerMatchHistoryAfterDatetime**[ResponseFormat]/{devId}/{signature}/{session_id}/{timestamp}/{startDatetime}/{playerId}</i><br/>Returns high level data regarding matches played in the past 30 days.<br/><br/>LIMITED TO THE 50 MOST RECENT MATCHES.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetPlayerMatchHistoryAfterDatetime”</b> method</td>
		<td>1b67256b4acf15dc0b2fceec0cd7085b</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
	<tr>
		<td>startDatetime</td>
		<td>The startDatetime format must be precisely <b>“yyyyMMddHHmmss”</b></a></td>
		<td>20180711</td>
	</tr>
        <tr>
		<td>playerId</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#player" title="Player">Player</a></td>
		<td>123</td>
	</tr>
</table>

**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetPlayerMatchHistoryAfterDatetimeJSON/1004/0eae1e63636000af32bf350606d8f0cf/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/20180711/123

**Response**: JSON
```json
{
	"name": "RealmHero",
	"id": 123,
	"matches": [{
		"match_id": 526153,
		"match_datetime": "6\/14\/2018 5:14:27 PM",
		"match_duration_secs": 1243,
		"map_game": "LIVE Royale Map",
		"match_queue_name": "Duo",
		"match_queue_id": 475,
		"class_name": "Mage",
		"class_id": 2285,
		"team_id": 123828,
		"region": "Brazil",
		"gold": 0,
		"kills": 1,
		"creeps": 1,
		"assists": 0,
		"deaths": 1,
		"minutes": 8,
		"time_in_match_seconds": 513,
		"placement": 17,
		"damage": 2295,
		"damage_taken": 1949,
		"healing_player": 325,
		"healing_player_self": 308,
		"healing_bot": 0,
		"killing_spree_max": 1,
		"damage_mitigated": 1500,
		"damage_done_in_hand": 300,
		"wards_mines_placed": 94
	}]
}
```
***
## Get Player Stats
><i>/**GetPlayerStats**[ResponseFormat]/{devId}/{signature}/{session_id}/{timestamp}/{playerId}</i><br/>Returns player stats for each [Queue Id](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#queue-ids) and [Class](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#class-ids-and-names) combination.<br/><br/><b>Average_placement</b> and placements are TBD based on query performance and will likely be that for only the past 30 days due to purging of the source table.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetPlayerStats”</b> method</td>
		<td>f7bd9ee8e379d848bee953f64e3848c3</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
	<tr>
		<td>playerId</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#player" title="Player">Player</a></td>
		<td>123</td>
	</tr>
</table>

**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetPlayerStatsJSON/1004/f7bd9ee8e379d848bee953f64e3848c3/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/123

**Response**: JSON
```json
{
	"id": 123,
	"aggregate_stats": {
		"games_played": 2521,
		"kills_player": 1371,
		"kills_bot": 46,
		"killing_spree_max": 25,
		"deaths": 2479,
		"assists": 1214,
		"duration_secs": 5210000,
		"damage_player": 220190,
		"damage_taken": 43790,
		"damage_done_in_hand": 210932,
		"damage_mitigated": 5942,
		"healing_player": 249.999985,
		"healing_player_self": 6635,
		"wins": 8,
		"losses": 1519,
		"wards_mines_placed": 11098,
		"earned_xp": 1575850,
		"earned_tokens": 1442,
		"average_placement": 23,
		"placements": {"1": 8, "2": 7, "3": 13, "4": 12, "... 28": 0, "29": 3}
	},
	"queue_class_stats": [{
		"match_queue_name": "Solo",
		"match_queue_id": 474,
		"class_name": "Warrior",
		"class_id": 2594,
		"stats": {
			"games_played": 521,
			"kills_player": 371,
			"kills_bot": 6,
			"killing_spree_max": 5,
			"deaths": 479,
			"assists": 214,
			"duration_secs": 52100,
			"damage_player": 22019,
			"damage_done_in_hand": 21832,
			"damage_taken": 4379,
			"damage_mitigated": 942,
			"healing_player": 249.999985,
			"healing_player_self": 663,
			"wins": 2,
			"losses": 519,
			"wards_mines_placed": 1098,
			"earned_xp": 157850,
			"earned_tokens": 442,
			"average_placement": 17,
			"placements": {"1": 2, "2": 4, "3": 3, "4": 3, "... 26": 0, "27": 1}
		}
	},
	{
		"match_queue_name": "Duo",
		"match_queue_id": 475,
		"class_name": "Warrior",
		"class_id": 2594,
		"stats": {
			"games_played": 521,
			"kills_player": 371,
			"kills_bot": 6,
			"killing_spree_max": 5,
			"deaths": 479,
			"assists": 214,
			"duration_secs": 52100,
			"damage_player": 22019,
			"damage_done_in_hand": 21423,
			"damage_taken": 4379,
			"damage_mitigated": 942,
			"healing_player": 249.999985,
			"healing_player_self": 663,
			"wins": 2,
			"losses": 519,
			"wards_mines_placed": 1098,
			"earned_xp": 157850,
			"earned_tokens": 442,
			"average_placement": 17,
			"placements": {"1": 2, "2": 4, "3": 3, "4": 3, "... 26": 0, "27": 1}
		}
	}]
}
```
***
## Get Player Status
><i>/**GetPlayerStatus**[ResponseFormat]/{devId}/{signature}/{session_id}/{timestamp}/{playerId}</i><br/>Returns [``player online/offline status``](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#player-status).

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“GetPlayerStatus”</b> method</td>
		<td>7eb731fd427f950cd89b5a993decd9cb</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
	<tr>
		<td>playerId</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#player" title="Player">Player</a></td>
		<td>RealmHero</td>
	</tr>
</table>

<br/><br/>
**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/GetPlayerStatusJSON/1004/7eb731fd427f950cd89b5a993decd9cb/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/RealmHero

**Response**: JSON
```json
{
	"match_id": 1181882,
	"personal_status_message": null,
	"ret_msg": null,
	"status": "In Game",
	"status_id": 3
}
```

**Requesting XML**: http://api.realmroyale.com/realmapi.svc/GetPlayerStatusXML/1004/7eb731fd427f950cd89b5a993decd9cb/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/RealmHero

**Response**: XML
```XML
<playerStatus xmlns="http://schemas.datacontract.org/2004/07/RealmApi" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
	<match_id>1181882</match_id>
	<personal_status_message i:nil="true"/>
	<ret_msg i:nil="true"/>
	<status>In Game</status>
	<status_id>3</status_id>
</playerStatus>
```
***

## Search Players
><i>/**SearchPlayers**[ResponseFormat]/{devId}/{signature}/{session_id}/{timestamp}/{playerId}</i><br/>Returns up to 500 players with playerName <i>starting with</i> parameter provided.

<table>
	<tr>
		<th>Parameter</th>
		<th>Description</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>ResponseFormat</td>
		<td>JSON or XML</td>
		<td>json</td>
	</tr>
	<tr>
		<td>devID</td>
		<td>The devID from your <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials" title="Credentials">Credentials</a></td>
		<td>1004</td>
	</tr>
	<tr>
		<td>signature</td>
		<td>The <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#signature" title="Signature">Signature</a> of <b>“SearchPlayers”</b> method</td>
		<td>3ac7acf3cfb324d8da4c79a9e40730e7</td>
	</tr>
	<tr>
		<td>session_id</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#sessions">Session</a></td>
		<td>1465AFCA32DBDB800CEF8C72F296C52C</td>
	</tr>
	<tr>
		<td>timestamp</td>
		<td>The current <a href="https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#timestamp" title="Timestamp">Timestamp</a></td>
		<td>20180628012612</td>
	</tr>
	<tr>
		<td>playerId</td>
		<td>A valid <a href="https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#player" title="Player">Player</a></td>
		<td>RealmHero</td>
	</tr>
</table>

<br/><br/>
**Requesting JSON**: http://api.realmroyale.com/realmapi.svc/searchPlayersJSON/1004/3ac7acf3cfb324d8da4c79a9e40730e7/1465AFCA32DBDB800CEF8C72F296C52C/20180628012612/RealmHero

**Response**: JSON
```json
[
	{
		"id": 53198,
		"name": "RealmHeroine",
		"ret_msg": null,
		"steam_id": 76561198132255826
	},
	{
		"id": 1741198,
		"name": "RealmHero",
		"ret_msg": null,
		"steam_id": 76561198117389412
	}
]
```

***
# API Parameters Details

## Classes
> There are multiple Classes in Realm Royale. Each one has its own unique abilities and fighting style.<br/><br/>Each class has a unique passive bonus, movement ability, and 4 special abilities.<br/>Additionally each class can craft a unique weapon at the forge.

There are currently 5 playable classes: 
<table>
	<tr>
		<th>ID</th>
		<th>Name</th>
		<th>In-Game Name</th>
		<th>Image</th>
	</tr>
	<tr>
		<td>2285</td>
		<td>Male Tank</td>
		<td>Warrior</td>
		<td><img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/c/c4/Icon_Class_Warrior.png"/></td>
	</tr>
	<tr>
		<td>2493</td>
		<td>Female Damage</td>
		<td>Hunter</td>
		<td><img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/7/7e/Icon_Class_Hunter.png"/></td>
	</tr>
	<tr>
		<td>2494</td>
		<td>Female Support</td>
		<td>Mage</td>
		<td><img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/0/07/Icon_Class_Mage.png"/></td>
	</tr>
	<tr>
		<td>2495</td>
		<td>Male Utility</td>
		<td>Engineer</td>
		<td><img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/9/96/Icon_Class_Engineer.png"/></td>
	</tr>
	<tr>
		<td>2496</td>
		<td>Male Flank</td>
		<td>Assassin</td>
		<td><img src="https://d1u5p3l4wpay3k.cloudfront.net/realmroyale_gamepedia_en/0/00/Icon_Class_Assassin.png"/></td>
	</tr>
</table>

***

## Date

><i>A DateTime formatted to ``yyyyMMdd``</i><br/><br/>Will be like “20180711” - for Jul 11, 2018

***

## Hour

To avoid HTTP timeouts in the [``GetMatchIdsByQueue``](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#get-match-ids-by-queue) method, you can now specify a 10-minute window within the specified {hour} field to lessen the size of data returned by appending a “,mm” value to the end of {hour}. For example, to get the match Ids for the first 10 minutes of hour 3, you would specify {hour} as “3,00”.  This would only return the Ids between the time 3:00 to 3:09.  Rules below:
			Only valid values for mm are “00”, “10”, “20”, “30”, “40”, “50”
			To get the entire third hour worth of Match Ids, call [``GetMatchIdsByQueue``](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#get-match-ids-by-queue) 6 times, specifying the following values for {hour}: “3,00”, “3,10”, “3,20”, “3,30”, “3,40”, “3,50”. 
			The standard, full hour format of {hour} = “hh” is still supported.

***

## Language

><i>The language Id that you want results returned in. Default is 1.</i>

<table>
	<tr>
		<th>ID</th>
		<th>Language</th>
	</tr>
	<tr>
		<td>1</td>
		<td>English</td>
	</tr>
	<tr>
		<td>2</td>
		<td>German</td>
	</tr>
	<tr>
		<td>3</td>
		<td>French</td>
	</tr>
	<tr>
		<td>5</td>
		<td>Chinese</td>
	</tr>
	<tr>
		<td>7</td>
		<td>Spanish</td>
	</tr>
	<tr>
		<td>9</td>
		<td>Spanish (Latin America)</td>
	</tr>
	<tr>
		<td>10</td>
		<td>Portuguese</td>
	</tr>
	<tr>
		<td>11</td>
		<td>Russian</td>
	</tr>
	<tr>
		<td>12</td>
		<td>Polish</td>
	</tr>
	<tr>
		<td>13</td>
		<td>Turkish</td>
	</tr>
</table>

***

## Match ID

><i>The id of the match.</i><br/><br/>Can be obtained from [``GetPlayerMatchHistory``](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#get-player-match-history), [``GetPlayerMatchHistoryAfterDateTime``](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#get-player-match-history-after-datetime) & [``GetMatchIdsByQueue``](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#get-match-ids-by-queue).

***


## Player

This may either be a,) the Player Name, or b.) the Hirez internally stored player_id (available to API developers via the /getplayer API method).
		PlayerId  (int)- This is the Player ID.
		Player Name (string) - This is the Player Name.
		SteamID (int) - This is the Player Steam ID.

***


## Player Status
Returns Player Status as follows:
<table>
	<tr>
		<th>ID</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>0</td>
		<td>Offline</td>
	</tr>
	<tr>
		<td>1</td>
		<td>In Lobby (basically anywhere except god selection or in game)</td>
	</tr>
	<tr>
		<td>2</td>
		<td>god Selection (player has accepted match and is selecting god before start of game)</td>
	</tr>
	<tr>
		<td>3</td>
		<td>In Game (match has started)</td>
	</tr>
	<tr>
		<td>4</td>
		<td>Online (player is logged in, but may be blocking broadcast of player state)</td>
	</tr>
	<tr>
		<td>5</td>
		<td>Unknown (player not found)</td>
	</tr>
</table>

***

### Queue
The id of the game mode (last updated 2018-06-30):
<table>
	<tr>
		<th>ID</th>
		<th>Name</th>
		<th>In-game name</th>
	</tr>
	<tr>
		<td>474</td>
		<td>Solo</td>
		<td>LIVE Solo</td>
	</tr>
	<tr>
		<td>475</td>
		<td>Duo</td>
		<td>LIVE Duo</td>
	</tr>
	<tr>
		<td>476</td>
		<td>Quad</td>
		<td>LIVE Quad</td>
	</tr>
</table>

***

## Ranking Criteria

<table>
	<tr>
		<th>ID</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>1</td>
		<td>Team Wins</td>
	</tr>
	<tr>
		<td>2</td>
		<td>Team Average Placement (shown below)</td>
	</tr>
	<tr>
		<td>3</td>
		<td>Individual Average Kills</td>
	</tr>
	<tr>
		<td>4</td>
		<td>Winrate</td>
	</tr>
</table>

***
