## Use-cases
###Joining a groupchat:
* Alice sends Bob invite request (knows Bob directly or gets Bob info from announcing mechanism)
* Bob replies with invite response
* Alice sends Bob sync request
* Bob replies with sync response
* Alice joins group and broadcasts herself to the rest of the group (GM_NEW_PEER)
* Chat members get Alice's message, check her certificate and add her as a new peer

###Announcing and finding group chat online members:
* Alice is a member of a group chat with **chatid**
* Alice goes online and sends an _announce request_ to _n_ of her close DHT nodes, who are closest to **chatid**
* Any node who receives an _announce request_ will try to relay the request to any of its _n_ close DHT nodes whose IDs are closer to the **chatid** than itself. If a node has no close DHT nodes that are closer than itself, it becomes the bucket node.
* Bucket nodes save Alice's **peerid** together with the **chatid** and ip address in the **announced_nodes** list
* Bob wants to join group chat with **chatid**. He sends a _get announced nodes request_ to _n_ of his close DHT nodes, which are closest to **chatid**. In the request he s
* Any node who receives a _get announced nodes request_ will first check if they're storing the requested group's node. If not, it will relay the request to its _n_ close DHT nodes whose IDs are closer to the **chatid** than itself.
* Nodes who have a match for Bob's request will respond to Bob with all of its matching **peerid**s of nodes who match Alice's **chatid** with a _send announced nodes resonse_