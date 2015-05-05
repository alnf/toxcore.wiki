###Joining a groupchat with friend invite:
* Alice and Bob are tox friends. 
* Bob sends Alice an invite to the particular chat (PACKET_ID_INVITE_GROUPCHAT, GP_FRIEND_INVITE).
* Alice accepts invite and sends handshake/invite request (GH_REQUEST, HS_INVITE_REQUEST, GP_INVITE_REQUEST).
* Bob sends handshake/invite response (GH_RESPONSE, GP_INVITE_RESPONSE)
* Alice sends Bob sync request (GP_SYNC_REQUEST)
* Bob replies with the list of peers ids and ips (GP_SYNC_RESPONSE)
* Alice joins group and exchanges the information with every peer in the obtained list (GP_PEER_INFO_REQUEST, GP_PEER_INFO_RESPONSE)
* Chat members get Alice's message, check her certificate and add her as a new peer

###Announcing and finding group chat online members:
* Alice is a member of a group chat with **chatid**
* Alice comes online and sends an _announce request_ to _n_ of her close DHT nodes whose IDs are closest to **chatid** (if Alice cannot find such nodes, e.g. Alice is the closes, she send _announce request_ to random DHT nodes, cause we want to avoid storing our own announces)
* Any node who receives an _announce request_ will try to relay the request to any of its _n_ close DHT nodes whose IDs are closer to the **chatid** than itself. If a node has no close DHT nodes that are closer than itself, it becomes the bucket node.
* Bucket nodes save Alice's **peerid** together with the **chatid** and ip address in the **announced_nodes** list
* Bob wants to join a group chat with **chatid**. He sends a _get announced nodes request_ to _n_ of his close DHT nodes which are closest to **chatid**.
* Any node which receives a _get announced nodes request_ will first check if it is holding the requested group's nodes. If not, it will relay the request to its _n_ close DHT nodes whose IDs are closer to the **chatid** than its own.
* Nodes, which have a match for Bob's request, will respond to Bob with a _send announced nodes_ repsonse containing _n_ nodes (**peerid**, ip) that are members of **chatid**