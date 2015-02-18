Documentation on new distributed tox group chats (GC).

* [General GC rules](https://github.com/alnf/toxcore/wiki/New-Group-Chats)
* [Announcing mechanism](https://github.com/alnf/toxcore/wiki/New-Group-Chats)
* [Custom lossless and sync](https://github.com/alnf/toxcore/wiki/New-Group-Chats)
* [Protocol description](https://github.com/alnf/toxcore/wiki/New-Group-Chats)

# Group chat general rules:

1. Upon chat creation, the would-be founder generates a new permanent keypair, the public part of which is considered the **chatid**. However, founder also generates his own keypair, which is neccessary for specific chat types (will be described below).
2. Every new peer connecting to the group chat generates a new keypair (public part is considered *peerid*), which is unique to a given groupchat. Keypair could be persistent as well as temporary, depending on the user preferences (security level) and chat type.
3. Each keypair consists of ENCRYPTION_KEY + SIGNATURE_KEY, so it's longer than usual tox IDs. SIG_KEY is used for certificates (we're also considering signing each message for custom sync mechanism independent of transfer protocols, see sync doc).
4. There are two possible ways how to join the chat: get direct invite from your friend (whose **clientid** you know) and find online chat members with the help of announcing mechanism. The latter needs explanation.
5. Announcing. The group chat members, which go online, store (chatid, peerid, ip) in DHT (namely, in nodes closest to **chatid** ENCRYPTION_KEY). Every user, who wants to join the chat, searches nodes closest to **chatid** in order to get online members. After that user initiates invite request. Important security note: with current implementation it is possible to match **peerid** with **dhtid** (considering it poses some threat, cause dhtid is temporary anyway), but if and only if dht node, which receives info about announcing chat peer (chatid, peerid, ip) has peer's dhtid in close dht list and deliberately searching it by ip. However, there is a fix to it (might be implemented later). 
6. Inviter and invitee creates the **invite certificate**, which is signed by both of them and holds inviter and invitee **clientid** and time of creation. Invitee stores the certificate to show it to other chat members and prove his legitimacy (not neccessary in anarchy chat types). The special case is founder invite certificate: the founder's inviter is **chatid**, so every user can easily verify, that founder is indeed the founder.
7. The founder issues **OP certificates** to would-be moderators which are signed by his key and thus can be readily verified against his **clientid**. The certificates optionally could have an expiration date.
8. Moderators can further delegate their power with their own **OP certificates**. The legitimacy of any operator action can be established by tracing the chain of certificates up towards the founder key.
9. Founder and moderators may issue **negative certificates** which signal that a certain member is under some sanctions (e.g. ban). For consistency only founder can issue **negative certificates** for the moderator to take his rights back.
10. When moderator bans some user he just sends **negative certificate** to all chat members requesting not to send anything to banned user, because in uncentralized model there is no mechamism to "physically" ban someone.
11. It is the duty of the users of chat to hold and distribute certificates, so that they can be used in event of an actual person in question's absence. When user goes online he syncs with closest peers to get new information about group chat.
12. To trim certificate chain users request for certs replacement whenever founder/op is online, so the certs will be signed by founder/op. This functionality could be optional in case we need to track down information.
13. **Exposé packet** allows two users to discover their true (non-chat) identities by mutual consent (however, it is not possible to do in secure way for both sides, cause one side can always create fake id and give in to other site, while obatining other site's real id).
14. If users A and B have the same nicknames the right to hold nickname belongs to user, whose certificate were signed first. Every chat member should reply with message "Change nickname", until user changes his nickname to unique one.
15. When chat member goes online he _announces_ himself by adding his ID to group chat DHT entry. However, "bad" nodes, who are not members of the chat could flood the entry. There are two possible solution. First one: get several announced nodes (already implemented) and compare information received from them (comparison is on the client level). Second one (not implemented): every chat member tries to replace his invite certificate with invite certificate signed by chatid, so new member could easily verify announced chat member legitimacy even before joining. Moreover, we can forbid to store in DHT entries not signed by chatid.
16. Whenever it is possible user himself initiates the event (sending info about himself, sending message, sending message about current status etc). Currently we favor model where user announces being online or going offline, whether others still ping everybody but with less frequency.
17. For group chat **A/V**:
 - (c) irungentoo. Peer in the group chat is sending A/V data to 4 peers. Those 4 peers start reporting 25% packet loss. This means that peer should drop one of the peers and send it to 3 instead. On the other end if there's a peer sending A/V data to 2 peers and they both report 2% packet loss. That means he can try sending it to 3 peers. Your packets will have some kind of number on them. That's how you calculate how much get lost. If only one reports packet loss it means it's that peer which is the problem, so it should be dropped if the packet loss is way too high.

# Protocol

### Packets types

**Group packet**

* NET_PACKET_GC_MESSAGE 80

**Group sub-packets**

* GP_BROADCAST 0
* GP_INVITE_REQUEST 1
* GP_INVITE_RESPONSE 2
* GP_INVITE_RESPONSE_REJECT 3
* GP_SYNC_REQUEST 4
* GP_SYNC_RESPONSE 5
* GP_FRIEND_INVITE 6
* GP_MESSAGE_ACK 7

**Group announce packets**

* NET_PACKET_GCA_ANNOUNCE        81 
* NET_PACKET_GCA_GET_NODES       82
* NET_PACKET_GCA_SEND_NODES      83 
* NET_PACKET_GCA_PING_REQUEST    84
* NET_PACKET_GCA_PING_RESPONSE   85  

### Certificates types

* GC_BAN
* GC_PROMOTE_OP
* GC_REVOKE_OP
* GC_SILENCE
* GC_INVITE

### Roles types

* GR_FOUNDER
* GR_OP
* GR_USER
* GR_OBSERVER
* GR_BANNED

### Status types

* GS_NONE
* GS_AWAY
* GS_BUSY
* GS_OFFLINE

### Invite rejection types

* GJ_NICK_TAKEN
* GJ_GROUP_FULL
* GJ_INVITES_DISABLED
* GJ_INVITE_FAILED

### Important constants

* ENC_PUBLIC_KEY crypto_box_PUBLICKEYBYTES
* ENC_SECRET_KEY crypto_box_SECRETKEYBYTES
* SIG_PUBLIC_KEY crypto_sign_PUBLICKEYBYTES
* SIG_SECRET_KEY crypto_sign_SECRETKEYBYTES
* EXT_SECRET_KEY (ENC_SECRET_KEY + SIG_SECRET_KEY)
* EXT_PUBLIC_KEY (ENC_PUBLIC_KEY + SIG_PUBLIC_KEY)
* SIGNATURE_SIZE crypto_sign_BYTES

### Certificates

**Invite certificate**

Certificate type + Invitee key + Time stamp + Invitee signature + Inviter key + Time stamp + Inviter signature:
* INVITE_CERT_SIGNED_SIZE (1 + EXT_PUBLIC_KEY + TIME_STAMP + SIGNATURE_SIZE + EXT_PUBLIC_KEY + TIME_STAMP + SIGNATURE_SIZE)
* SEMI_INVITE_CERT_SIGNED_SIZE (1 + EXT_PUBLIC_KEY + TIME_STAMP + SIGNATURE_SIZE)

**Role certificate**

Certificate type + Target key + Source key + Time stamp + Source signature:
* ROLE_CERT_SIGNED_SIZE (1 + EXT_PUBLIC_KEY + EXT_PUBLIC_KEY + TIME_STAMP + SIGNATURE_SIZE)

### Group packet protocols

* **Invite request**

`
Plaintext Header:
[NET_PACKET_GC_MESSAGE (1 byte)]
[hash_id (4 bytes)]
[Sender EXT_PUB_KEY (64 bytes)]
[Random nonce (24 bytes)]`

`
Encrypted with ENC_SECRET_KEY of sender and ENC_PUBLIC_KEY of receiver:  
[GP_INVITE_REQUEST (1 byte)]  
[invite_cert (SEMI_INVITE_CERT_SIGNED_SIZE bytes)]  
[Sender nick_len (2 bytes)]  
[Sender nick (nick_len bytes)]  
[Sender status (1 byte)]`

* **Invite response**

`
Plaintext Header:
[NET_PACKET_GC_MESSAGE (1 byte)]
[hash_id (4 bytes)]
[Sender EXT_PUB_KEY (64 bytes)]
[Random nonce (24 bytes)]`

`
Encrypted with ENC_SECRET_KEY of sender and ENC_PUBLIC_KEY of receiver:
[GP_INVITE_RESPONSE (1 byte)]
[invite_cert (INVITE_CERT_SIGNED_SIZE bytes)]]`

* **Invite response reject**

`
Plaintext Header:
[NET_PACKET_GC_MESSAGE (1 byte)]
[hash_id (4 bytes)]
[Sender EXT_PUBLIC_KEY (64 bytes)]
[Random nonce (24 bytes)]`

`
Encrypted with ENC_SECRET_KEY of sender and ENC_PUBLIC_KEY of receiver:
[GP_INVITE_RESPONSE_REJECT (1 byte)]
[Sender EXT_PUBLIC_KEY (64 bytes)]
[GROUP_JOIN_REJECTED type (1 byte)]`

* **Sync request**

`
Plaintext Header:
[NET_PACKET_GC_MESSAGE (1 byte)]
[hash_id (4 bytes)]
[Sender EXT_PUBLIC_KEY (64 bytes)]
[Random nonce (24 bytes)]`

`
Encrypted with ENC_SECRET_KEY of the sender and ENC_PUBLIC_KEY of the receiver:
[GP_SYNC_REQUEST (1 byte)]
[Sender EXT_PUBLIC_KEY (64 bytes)]
[last_synced_time (8 bytes)]`

* **Sync response**

`
Plaintext Header:
[NET_PACKET_GC_MESSAGE (1 byte)]
[hash_id (4 bytes)]
[Sender EXT_PUB_KEY (64 bytes)]
[Random nonce (24 bytes)]`

`
Encrypted with ENC_SECRET_KEY of sender and ENC_PUBLIC_KEY of receiver:
[GP_SYNC_RESPONSE (1 byte)]
[Sender EXT_PUB_KEY (64 bytes)]
[last_synced_time (8 bytes)]
[topic_len (2 bytes)]
[topic (topic_len bytes)]
[groupname_len (2 bytes)]
[groupname (groupname_len bytes)]
[num_peers (4 bytes)]
[peerlist (GC_GroupPeer * num_peers bytes)]`

* **Friend invite**

`
Encrypted with real ENC_SECRET_KEY of sender and real ENC_PUBLIC_KEY of receiver:
[GP_FRIEND_INVITE (1 byte)]
[chat_id EXT_PUBLIC_KEY (64 bytes)]
[self GC_Announce_Node (GC_Announce_Node bytes)]`

* **Message Acknowledgment**

`
Plaintext Header:
[NET_PACKET_GC_MESSAGE (1 byte)]
[hash_id (4 bytes)]
[Sender EXT_PUB_KEY (64 bytes)]
[Random nonce (24 bytes)]`

`
Encrypted with ENC_SECRET_KEY of sender and ENC_PUBLIC_KEY of receiver:
[GP_MESSAGE_ACK (1 byte)]
[Sender EXT_PUB_KEY (64 bytes)]
[Message_id (8 bytes)]
`
* **General Broadcast**

`
Plaintext Header: 
[NET_PACKET_GC_MESSAGE (1 byte)]
[hash_id (4 bytes)]
[Sender EXT_PUBLIC_KEY (64 bytes)]
[Random nonce (24 bytes)]`

`
Encrypted with ENC_SECRET_KEY of the sender and ENC_PUBLIC_KEY of the receiver:
[GP_BROADCAST (1 byte)]
[Sender EXT_PUBLIC_KEY (64 bytes)]
[broadcast_type (1 byte)]
[Message_id (8 bytes)]
[Timestamp (8 bytes)]
[Data (arbitrary bytes)]`

* Broadcast types

* GM_PING - ping sent every ~60 seconds by every peer `[(no data)]`
* GM_STATUS - status change `[uint8_t status_type (1 byte)]`
* GM_NEW_PEER - Announce a new peer to the entire group `[peer (sizeof(Group_Peer) bytes)]`
* GM_CHANGE_NICK - name change `[uint8_t *nick (length bytes)]`
* GM_CHANGE_TOPIC - Topic change `[uint8_t *topic (length bytes)]`
* GM_PLAIN_MESSAGE - Group chat message `[uint8_t *message (length bytes)]`
* GM_ACTION_MESSAGE - Group chat action-message `[uint8_t *action (length bytes)]`
* GM_PRVT_MESSAGE - Group chat private message `[uint8_t *prvt_message (length bytes)]`
* GM_OP_CERTIFICATE - Issue an operator certificate `[uint8_t *certificate (ROLE_CERT_SIGNED_SIZE bytes)]`
* GM_PEER_EXIT - Announce a peer exiting the group `[uint8_t *part_message (length bytes)]`

### Group announce packet protocols
* **Announce request**

`
Plaintext Header:  
[NET_PACKET_GCA_ANNOUNCE (1 byte)]  
[Sender DHT ENC_PUBLIC_KEY (32 bytes)]  
[Random nonce (24 bytes)]`

`
Encrypted with DHT ENC_SECRET_KEY of the sender and DHT ENC_PUBLIC_KEY of the receiver:
[NET_PACKET_GCA_ANNOUNCE (1 byte)]
[Chat ID EXT_PUBLIC_KEY (64 bytes)]
[GC_Announce_Node of announcer (sizeof GC_Announce_Node bytes)]
[Timestamp (4 bytes)]
[Signature by SIG_SECRET_KEY of Announcer (64 bytes)]`

* **Get announced nodes request**

`
Plaintext Header:
[NET_PACKET_GCA_GET_NODES (1 bytes)]
[Sender DHT ENC_PUBLIC_KEY (32 bytes)]
[Random nonce (24 bytes)]`

`
Encrypted with DHT ENC_SECRET_KEY of the sender and DHT ENC_PUBLIC_KEY of the receiver: 
[NET_PACKET_GCA_GET_NODES (1 byte)]
[Chat_id (64 bytes)]
[request_id (8 bytes)]
[GC_Announce_Node of requester (sizeof GC_Announce_Node bytes)]
[timestamp (8 bytes)]]
[signature (SIGNATURE_SIZE bytes)]`

* **Send announced nodes response**

`
Plaintext Header:
[NET_PACKET_GCA_GET_NODES (1 bytes)]
[Sender DHT ENC_PUBLIC_KEY (32 bytes)]
[Request ID (8 bytes)]
[Random nonce (24 bytes)]`

`
Encrypted with DHT ENC_SECRET_KEY of the sender and DHT ENC_PUBLIC_KEY of the receiver:
[NET_PACKET_GCA_SEND_NODES (1 byte)]
[num_nodes (4 bytes)]
[nodes (num_nodes * sizeof GC_Announce_Node bytes)]
[request_id (8 bytes)]]`

* **Ping request**

`
Plaintext Header:
[NET_PACKET_GCA_PING_REQUEST (1 byte)]
[Sender DHT ENC_PUBLIC_KEY (32 bytes)]
[Recipient group ENC_PUBLIC_KEY (32 bytes)]
[nonce (24 bytes)]`

`
Encrypted with DHT ENC_SECRET_KEY of the sender and group ENC_PUBLIC_KEY of the receiver:
[NET_PACKET_GCA_PING_REQUEST (1 byte)]
[ping_id (8 bytes)]`

* **Ping response**

`
Plaintext Header:
[NET_PACKET_GCA_PING_RESPONSE (1 byte)]
[Sender DHT ENC_PUBLIC_KEY (32 bytes)]
[nonce (24 bytes)]`

`
Encrypted with DHT ENC_SECRET_KEY of the sender and DHT ENC_PUBLIC_KEY of the receiver:
[NET_PACKET_GCA_PING_RESPONSE (1 byte)]
[ping_id (8 bytes)]`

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