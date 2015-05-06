### Glossary
* **key pair** - Denotes public and secret keys. There are always two key pairs, one for authentication encryption (enc key) and one for public key signature (sig key).
* **chatid** - Chat identifier, which is used by peers to find the chat via DHT lookups. The chat ID is equal to the group's public sig key, which the enc key is derived from.
* **peerid** - peer identifier, used as a general term here as a contrast to chatid. The peer ID is the equal to a peer's public enc key.

### Rules

1. Upon chat creation, the would-be founder generates a new permanent keypair, the public part of which is considered the **chatid**. The founder also generates his own keypair, which is accessory if he wants to have a temporary **peerid** (in this case he signs his new invite cert with **chatid** each time he has a new **peerid**).
2. Every new peer connecting to the group chat generates a new permanent encryption and signature keypair, which are unique to a given groupchat and persistent between client restarts.
3. There are two possible ways to join the chat: get a direct invite from your Tox friend, or find online chat members via the announcing mechanism (public groups only).
4. Announcing. The group chat members which go online store (chatid, peerid, ip) in the DHT (namely, in nodes closest to **chatid**). Users who wants to join the chat search for nodes closest to the **chatid** in order to find online members of the respective group and initiate an invite request.
5. The founder issues **OP certificates** to would-be moderators, which are signed by his key and can thus be readily verified against his **peerid**. The certificates optionally could have an expiration date.
6. Moderators can further delegate their power with their own **OP certificates**. The legitimacy of any operator action can be established by tracing the chain of certificates up towards the founder key.
7. Founder and moderators may issue **negative certificates**, which signal that a certain member is under some sanctions (e.g. ban). For consistency, only the founder can issue **negative certificates** for the moderator to take his rights back.
8. When a moderator bans a user he sends a **negative certificate** to all chat members requesting them to delete the peer from their peer list and add their IP address along with the certificate to a ban list.
9. It is the duty of the chat members to hold and distribute certificates, so that they can be used in case the actual person in question (issuer) is absent.
10. To trim the certificate chain, users request for certs replacement whenever user with shorter certificates chain is online to sign new invite cert. The root signature for all certificates should be that of the group founder.
11. A peer cannot use the nick of another peer present in the group.
12. When a user comes online, he gets a peer list (enc key and ip) from his inviter and initiates the handshake protocol with all the peers in the list.
13. Every peer sends all broadcast messages directly to their peers (no relaying using close peers etc).
14. For group chat **A/V**:
 - (c) irungentoo idea. A peer in the group chat is sending A/V data to 4 peers. Those 4 peers start reporting 25% packet loss. This means that the sending peer should drop one of the peers and send to 3 instead. On the other end, if there's a peer sending A/V data to 2 peers and they both report 2% packet loss, that means he can try sending to 3 peers. Your packets will have some kind of number on them. That's how you calculate how much is geting lost. If only one peer reports packet loss, it means it's that peer which is the problem, so it should be dropped, if the packet loss is way too high.