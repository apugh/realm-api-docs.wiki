# Contents
1. [Ping](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#ping)
2. [Create Session](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#create-session)
3. [Test Session](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#test-session)
4. [Get Player](https://github.com/apugh/realm-api-proposal/wiki/Methods-&-parameters#get-player)
# Connectivity

### Ping
**/ping**[ResponseFormat]

A quick way of validating access to the Hi-Rez API.

### Create Session
**/createsession**[ResponseFormat]/{developerId}/{signature}/{timestamp}

A required step to Authenticate the developerId/signature for further API use.

### Test Session
**/testsession**[ResponseFormat]/{developerId}/{signature}/{session}/{timestamp}

A means of validating that a session is established.

# APIs

### Get Player

**/getPlayer**[ResponseFormat]/{developerId}/{signature}/{session}/{timestamp}/{player}/hirez
