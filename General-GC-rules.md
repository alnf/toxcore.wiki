### Glossary
* **keypair** - denotes public and secret keys. There are always two key pairs, one for authentication encryption (enc key) and one for public key signature (sig key) (encryption key is converted from signature key, but not vice versa)
* **chatid** - chat identifier, which is used by peers to find the chat, which is in fact sig key
* **peerid** - peer identifier, used as a general term here as a contrast to chatid, in most cases enc key is used as peerid, while sig key is needed with the certificates only

### Rules

1. Upon chat creation, the would-be founder generates a new permanent keypair, the public part of which is considered the **chatid**. The founder also generates his own keypair, which is accessory if he wants to have a temporary **peerid** (in this case he signs his new invite cert with **chatid** each time he has a new **peerid**).
2. Every new peer connecting to the group chat generates a new keypair (public part is considered *peerid*), which is unique to a given groupchat. The keypair could be either persistent or temporary depending on the user preferences.
3. There are two possible ways how to join the chat: get a direct invite from your tox friend or find online chat members via the announcing mechanism.
4. Announcing. The group chat members which go online store (chatid, peerid, ip) in the DHT (namely, in nodes closest to **chatid**). Every user who wants to join the chat searches nodes closest to **chatid** in order to get online members and send invite request. It might happen that "bad" nodes, who are not members of the chat, could flood the DHT entry. There are several countermeasures. First: get several announced nodes and compare information received from them. Second one: check information received from announced node for consistency (e.g. check invite certs chain, which should be tracked down up to founder). Third one: if two announced nodes have different peers lists  .
5. Inviter and invitee create the **invite certificate**, which is signed by both of them and holds inviter and invitee **peerid** (sig key in this case) and time of creation. Invitee stores the certificate to show it to other chat members and prove his legitimacy (not neccessary in anarchy chat types though). The special case is a founder invite certificate: the founder's inviter is **chatid**, so every user can easily verify, that founder is indeed the founder.
6. The founder issues **OP certificates** to would-be moderators, which are signed by his key and can thus be readily verified against his **peerid**. The certificates optionally could have an expiration date.
7. Moderators can further delegate their power with their own **OP certificates**. The legitimacy of any operator action can be established by tracing the chain of certificates up towards the founder key.
8. Founder and moderators may issue **negative certificates**, which signal that a certain member is under some sanctions (e.g. ban). For consistency, only the founder can issue **negative certificates** for the moderator to take his rights back.
9. When a moderator bans some user he just sends **negative certificate** to all chat members requesting not to send anything to that banned user, because in a decentralized model there is no mechanism to "physically" ban someone.
10. It is the duty of the chat members to hold and distribute certificates, so that they can be used in case the actual person in question (issuer) is absent.
11. To trim the certificate chain, users request for certs replacement whenever user with shorter certificates chain is online to sign new invite cert. Ideally, in the end all the invite certificates should be signed by by founder/op. This functionality could be optional in case we need to track down information.

 When a user comes online, he syncs with his closest peers to get new information about the group chat.


13. If users A and B have same nicknames, the right to hold the nickname belongs to the user whose certificate was signed first. Every chat member should reply to the other user with a "change nickname" message, until he changes his nickname to a unique one.



15. Whenever it is possible, the user himself initiates the event (sending info about himself, sending a message, sending a message about current status etc). Currently, we favor a model where the user announces being online or going offline, while others still ping everybody but with less frequency.
16. For group chat **A/V**:
 - (c) irungentoo. A peer in the group chat is sending A/V data to 4 peers. Those 4 peers start reporting 25% packet loss. This means that the sending peer should drop one of the peers and send to 3 instead. On the other end, if there's a peer sending A/V data to 2 peers and they both report 2% packet loss, that means he can try sending to 3 peers. Your packets will have some kind of number on them. That's how you calculate how much is geting lost. If only one peer reports packet loss, it means it's that peer which is the problem, so it should be dropped, if the packet loss is way too high.