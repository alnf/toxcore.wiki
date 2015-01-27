# Group chat rules:

1. Necessary evil part: founder is the ultimate authority. Upon chat creation, the would-be founder generates a new permanent keypair, the public part of which is considered the **chatid**. However, founder also generates his own keypair, which potentially gives us possibility to move towards less founder-oriented model.
2. Every new peer connecting to the group chat generates a new parmanent keypair which is unique to a given groupchat _(how do we ensure users don't reuse id's for multiple chats? or should we ensure?)_.
3. Each keypair consists of ENCRYPTION_KEY + SIGNATURE_KEY, so it's longer than usual tox IDs. 
4. The group chat members, which go online, store (chatid, clientid) in DHT (nodes closest to **chatid** ENCRYPTION_KEY).
5. Every user, who wants to join the chat, searches nodes closest to **chatid** in order to get online members. After that user initiates invite request.
6. Inviter and invitee creates the **invite certificate**, which is signed both by them and holds inviter and invitee **clientid** and time of creation. Invitee stores the certificate to show it to other chat members and prove his legitimacy. The special case is founder invite certificate: the founder's inviter is **chatid**, so every user can easily verify, that founder is indeed the founder.
7. The founder issues **action certificates** to would-be moderators which are signed by his key and thus can be readily verified against his **clientid**. The certificates optionally could have an expiration date.
8. Moderators can further delegate their power with their own **action certificates**. The legitimacy of any action can be established by tracing the chain of certificates up towards the founder key.
9. Founder and moderators may issue **negative certificates** which signal that a certain member is under some sanctions. For consistency only founder can issue **negative certificates** for the moderator to take his rights back.
10. When moderator bans some user he just sends **negative certificate** to all chat members requesting not to send anything to banned user.
11. It is the duty of the users of chat to hold and distribute certificates, so that they can be used in event of an actual person in question's absence. When user goes online he syncs with closest peers to get new information about group chat.
12. **Exposé packet** allows two users to discover their true (non-chat) identities by mutual consent.
13. If users A and B have the same nicknames the right to hold nickname belongs to user, whose certificate were signed first. Every chat member should reply with message "Change nickname", until user changes his nickname to unique one.
14. When chat member goes online he _announces_ himself by adding his ID to group chat DHT entry. However, "bad" nodes, who are not members of the chat could flood the entry, therefore we propose following:
 - Every chat member tries to replace his invite certificate with invite certificate signed by chatid, so new member could easily verify announced chat member legitimacy even before joining. Moreover, we can forbid to store in DHT entries not signed by chatid.
15. Whenever it is possible user himself initiates the event (sending info about himself, sending message, sending message about current status etc). Currently we favor model where user announces being online or going offline, whether others still ping everybody but with less frequency.
16. For group chat **A/V**:
 - (c) irungentoo. Peer in the group chat is sending A/V data to 4 peers. Those 4 peers start reporting 25% packet loss. This means that peer should drop one of the peers and send it to 3 instead. On the other end if there's a peer sending A/V data to 2 peers and they both report 2% packet loss. That means he can try sending it to 3 peers. Your packets will have some kind of number on them. That's how you calculate how much get lost. If only one reports packet loss it means it's that peer which is the problem, so it should be dropped if the packet loss is way too high.

#Protocol

### Packets types

**General packet**

* NET_PACKET_GROUP_CHATS 48

**Subpackets**

* CRYPTO_PACKET_GROUP_CHAT_GET_NODES       48
* CRYPTO_PACKET_GROUP_CHAT_SEND_NODES      49
* CRYPTO_PACKET_GROUP_CHAT_BROADCAST       50
* CRYPTO_PACKET_GROUP_CHAT_INVITE_REQUEST  51
* CRYPTO_PACKET_GROUP_CHAT_INVITE_RESPONSE 52 
* CRYPTO_PACKET_GROUP_CHAT_SYNC_REQUEST  53
* CRYPTO_PACKET_GROUP_CHAT_SYNC_RESPONSE 54 

### Certificates types

* CERT_INVITE         0
* CERT_BAN            1
* CERT_OP_CREDENTIALS 2

### Roles types

* FOUNDER_ROLE        0
* OP_ROLE             1
* USER_ROLE           2
* HUMAN_ROLE          4
* ELF_ROLE            8
* DWARF_ROLE         16

### Status types

* ONLINE_STATUS 0
* ONFFLINE_STATUS 1
* AWAY_STATUS 2
* BUSY_STATUS 3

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
* INVITE_CERTIFICATE_SIGNED_SIZE (1 + EXT_PUBLIC_KEY + TIME_STAMP + SIGNATURE_SIZE + EXT_PUBLIC_KEY + TIME_STAMP + SIGNATURE_SIZE)
* SEMI_INVITE_CERTIFICATE_SIGNED_SIZE (1 + EXT_PUBLIC_KEY + TIME_STAMP + SIGNATURE_SIZE)

**Common certificate**

Certificate type + Target key + Source key + Time stamp + Source signature:
* COMMON_CERTIFICATE_SIGNED_SIZE (1 + EXT_PUBLIC_KEY + EXT_PUBLIC_KEY + TIME_STAMP + SIGNATURE_SIZE)

### Detailed packets info

* Invite request

`[NET_PACKET_GROUP_CHATS (1 byte)][Sender EXT_PUBLIC_KEY (64 bytes))][Random nonce (24 bytes)][Encrypted with the nonce, ENC_SECRET_KEY of the sender and ENC_PUBLIC_KEY of the receiver:[CRYPTO_PACKET_GROUP_CHAT_INVITE_REQUEST (1 byte)][sender part of invite certificate (SEMI_INVITE_CERTIFICATE_SIGNED_SIZE)]]`

* Invite response

`[NET_PACKET_GROUP_CHATS (1 byte)][Sender EXT_PUBLIC_KEY (64 bytes))][Random nonce (24 bytes)][Encrypted with the nonce, ENC_SECRET_KEY of the sender and ENC_PUBLIC_KEY of the receiver:[CRYPTO_PACKET_GROUP_CHAT_INVITE_RESPONSE (1 byte)][complete invite certificate (INVITE_CERTIFICATE_SIGNED_SIZE)]]`

* Sync request

`[NET_PACKET_GROUP_CHATS (1 byte)][Sender EXT_PUBLIC_KEY (64 bytes))][Random nonce (24 bytes)][Encrypted with the nonce, ENC_SECRET_KEY of the sender and ENC_PUBLIC_KEY of the receiver:[CRYPTO_PACKET_GROUP_CHAT_SYNC_REQUEST (1 byte)][Sender EXT_PUBLIC_KEY (64 bytes))][Time stamp (sizeof(uint64_t))]]`

* Sync response

`[NET_PACKET_GROUP_CHATS (1 byte)][Sender EXT_PUBLIC_KEY (64 bytes))][Random nonce (24 bytes)][Encrypted with the nonce, ENC_SECRET_KEY of the sender and ENC_PUBLIC_KEY of the receiver:[CRYPTO_PACKET_GROUP_CHAT_SYNC_RESPONSE (1 byte)][Sender EXT_PUBLIC_KEY (64 bytes))][Number of peers (numpeers) (uint32_t)][Time stamp (sizeof(uint64_t))][List of group peers (sizeof(Group_Peer) * numpeers)]]`

* Broadcast

`[NET_PACKET_GROUP_CHATS (1 byte)][Sender EXT_PUBLIC_KEY (64 bytes))][Random nonce (24 bytes)][Encrypted with the nonce, ENC_SECRET_KEY of the sender and ENC_PUBLIC_KEY of the receiver:[CRYPTO_PACKET_GROUP_CHAT_BROADCAST (1 byte)][Sender EXT_PUBLIC_KEY (64 bytes))][Message ID (1 byte)][Data to send to everyone]]`

message ids:

* GROUP_CHAT_PING 0 - ping sent every ~60 seconds by every peer, no data
* GROUP_CHAT_STATUS 1 - status change [uint8_t (status id)]
* GROUP_CHAT_NEW_PEER 2 - tell everyone about a new peer in the chat [sizeof(Group_Peer)]
* GROUP_CHAT_CHANGE_NICK 3 - name change [namelen][uint8_t name[namelen]]
* GROUP_CHAT_CHANGE_TOPIC 4 - topic change [topiclen][uint8_t topic[topiclen]]
* GROUP_CHAT_MESSAGE 5 - chat message [messagelen][uint8_t message[messagelen]]
* GROUP_CHAT_ACTION 6 - issue an action certificate [INVITE_CERTIFICATE_SIGNED_SIZE]

* Announce request

`[NET_PACKET_ANNOUNCE_REQUEST (1 bytes)][Sender ENC_PUBLIC_KEY (32 bytes)][Random nonce (24 bytes)][ENC_SECRET_KEY of the sender and ENC_PUBLIC_KEY of the receiver: [Announcer EXT_PUBLIC_KEY (64 bytes)][Timestamp (4 bytes)][Chat ID ENC_PUBLIC_KEY (32 bytes)][Signature by SIG_SECRET_KEY of Announcer (64 bytes)]]`

* Announce response

Not needed as of now.

* Get announced nodes request

`[NET_PACKET_GET_ANNOUNCED_NODES (1 bytes)][Sender ENC_PUBLIC_KEY (32 bytes)][Random nonce (24 bytes)][ENC_SECRET_KEY of the sender and ENC_PUBLIC_KEY of the receiver: [Chat ID ENC_PUBLIC_KEY (32 bytes)][Request ID (4 bytes)]]`

* Send announced nodes response

`[NET_PACKET_SEND_ANNOUNCED_NODES (1 bytes)][Sender ENC_PUBLIC_KEY (32 bytes)][Random nonce (24 bytes)][ENC_SECRET_KEY of the sender and ENC_PUBLIC_KEY of the receiver: [Request ID (4 bytes)][Nodes amount (4 bytes)][Peers array EXT_PUBLIC_KEY (64 bytes) × Nodes Amount]]`

## Use-cases

###Adding new user:
* Alice sends Bob invite request
* Bob replies with invite response
* Alice sends Bob sync request
* Bob replies with sync response
* Alice initiates broadcast message with message id 16 to chat members, which she received with sync response
* Chat members get Alice's message, check her certificate and add her as new peer

###Announcing and finding group chat online members:
* Alice is a member of a group chat with **chatid**
* Alice goes online and sends _announce request_ to the bunch of nodes with ids closest to **chatid**
* Requested nodes save Alice's **clientid** together with **chatid** in **announced_nodes** list and sends her _announce response_
* Bob wants to join group chat with **chatid**. He sends _get announced nodes request_ to the bunch of nodes with ids closest to **chatid**
* Nodes response with Alice's **clientid** (or with the list of ids if Alice isn't the only one who announced herself) with _send announced nodes resonse_