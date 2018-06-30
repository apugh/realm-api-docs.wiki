## CSharp

## Python
#### Requeriments:
* [Requests](https://pypi.org/project/requests)
```python
import requests
from hashlib import md5 as getMD5Hash
from sys import version_info as pythonVersion
from datetime import datetime

class RealmAPI:
    defaultHeaders = { "user-agent": "RealmRoyaleAPIWrapper [Python/{0.major}.{0.minor}]".format (pythonVersion) }
    baseEndpoint = "http://api.realmroyale.com/realmapi.svc"
    def __init__ (self, devId: int, authKey: str):
        self.devId = devId;
        self.authKey = authKey;
    def __encode__ (self, _input, encodeType: str = "utf-8"):
        return str (_input).encode (encodeType)
    def __httpRequest__ (self, url):
        r = requests.get (url = url, headers = self.defaultHeaders)
        if r.status_code == 200:
            return r.json ()
    def generateSignature (self, method: str, timestamp = None):
        time = self.getTimeStamp () if timestamp is None else timestamp
        return getMD5Hash (self.__encode__ (self.devId) + self.__encode__ (method.lower ()) + self.__encode__ (self.authKey) + self.__encode__ (time)).hexdigest ()
    def getTimeStamp (self, format = "%Y%m%d%H%M%S"):
        return datetime.utcnow ().strftime (format)
    def createSession (self):
        uri = "{0}/createsessionjson/{1}/{2}/{3}".format (self.baseEndpoint, self.devId, self.generateSignature ("createsession"), self.getTimeStamp ())
        createSessionJSON = self.__httpRequest__ (uri)
        if (createSessionJSON.get ("ret_msg").lower () == "approved"):
            self.sessionId = createSessionJSON.get ("session_id")
    def ping (self):
        uri = "{0}/pingjson".format (self.baseEndpoint)
        pingJSON = self.__httpRequest__ (uri)
        return pingJSON
    def testSession (self, sessionId = None):
        session = self.sessionId if sessionId is None else sessionId
        uri = "{0}/testsessionjson/{1}/{2}/{3}/{4}".format (self.baseEndpoint, self.devId, self.generateSignature ("testsession"), session, self.getTimeStamp ())
        testSessionJSON = self.__httpRequest__ (uri)
        return testSessionJSON
    def getDataUsed (self):
        uri = "{0}/getdatausedjson/{1}/{2}/{3}/{4}".format (self.baseEndpoint, self.devId, self.generateSignature ("getdataused"), self.sessionId, self.getTimeStamp ())
        getDataUsedJSON = self.__httpRequest__ (uri)
        return getDataUsedJSON
    def getHiRezServerStatus (self):
        uri = "{0}/gethirezserverstatusjson/{1}/{2}/{3}/{4}".format (self.baseEndpoint, self.devId, self.generateSignature ("gethirezserverstatus"), self.sessionId, self.getTimeStamp ())
        getHiRezServerStatusJSON = self.__httpRequest__ (uri)
        return getHiRezServerStatusJSON
    def getPatchInfo (self):
        uri = "{0}/getpatchinfojson/{1}/{2}/{3}/{4}".format (self.baseEndpoint, self.devId, self.generateSignature ("getpatchinfo"), self.sessionId, self.getTimeStamp ())
        getPatchInfoJSON = self.__httpRequest__ (uri)
        return getPatchInfoJSON
    def getLeaderboard (self, queue, criteria):
        uri = "{0}/getleaderboardjson/{1}/{2}/{3}/{4}/{5}/{6}".format (self.baseEndpoint, self.devId, self.generateSignature ("getleaderboard"), self.sessionId, self.getTimeStamp (), queue, criteria)
        getPlayerJSON = self.__httpRequest__ (uri)
        return getPlayerJSON
    def getMatchDetails (self, matchID):
        uri = "{0}/getmatchdetailsjson/{1}/{2}/{3}/{4}/{5}".format (self.baseEndpoint, self.devId, self.generateSignature ("getmatchdetails"), self.sessionId, self.getTimeStamp (), matchID)
        getMatchDetailsJSON = self.__httpRequest__ (uri)
        return getMatchDetailsJSON
    def getPlayer (self, player, platform: str = "hirez"):
        uri = "{0}/getPlayerjson/{1}/{2}/{3}/{4}/{5}/{6}".format (self.baseEndpoint, self.devId, self.generateSignature ("getplayer"), self.sessionId, self.getTimeStamp (), player, platform)
        getPlayerJSON = self.__httpRequest__ (uri)
        return getPlayerJSON
    def getPlayerMatchHistory (self, player):
        uri = "{0}/getplayermatchhistoryjson/{1}/{2}/{3}/{4}/{5}".format (self.baseEndpoint, self.devId, self.generateSignature ("getplayermatchhistory"), self.sessionId, self.getTimeStamp (), player)
        getPlayerMatchHistoryJSON = self.__httpRequest__ (uri)
        return getPlayerMatchHistoryJSON
    def getPlayerStats (self, player):
        uri = "{0}/getplayerstatsjson/{1}/{2}/{3}/{4}/{5}".format (self.baseEndpoint, self.devId, self.generateSignature ("getplayerstats"), self.sessionId, self.getTimeStamp (), player)
        getPlayerStatsJSON = self.__httpRequest__ (uri)
        return getPlayerStatsJSON
    def getPlayerStatus (self, player):
        uri = "{0}/getplayerstatusjson/{1}/{2}/{3}/{4}/{5}".format (self.baseEndpoint, self.devId, self.generateSignature ("getplayerstatus"), self.sessionId, self.getTimeStamp (), player)
        getPlayerStatusJSON = self.__httpRequest__ (uri)
        return getPlayerStatusJSON

realmAPI = RealmAPI (devId=1004, authKey="23DF3C7E9BD14D84BF892AD206B6755C")
realmAPI.createSession ()
print (realmAPI.getDataUsed ())
print (realmAPI.getHiRezServerStatus ())
print (realmAPI.getPatchInfo ())
print (realmAPI.ping ())
print (realmAPI.testSession ())
print (realmAPI.getMatchDetails ("1196651"))
print (realmAPI.getPlayer ("RealmHero"))
print (realmAPI.getPlayerMatchHistory (123))
print (realmAPI.getPlayerStats (123))
print (realmAPI.getPlayerStatus ("RealmHero"))
```