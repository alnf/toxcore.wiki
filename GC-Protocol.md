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