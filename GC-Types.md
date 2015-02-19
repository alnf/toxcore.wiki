We cannot physically force people to do smth in distibuted chat. It means if we want to ban someone we need to ask everybody to stop talking and receiving messages from banned user. The same applies to different chat types, as long as majority follows the rules - the chat is of certain type.

The chat rules should be stored in **chat manifest** and distributed among everybody, e.g. peer should receive chat manifest when joining for the first time. The chat manifest should be signed with the *chatid*, so nobody can change it.

**Chat Manifest**

* Access type: `[Private, Public]`. Private means we do not allow to join via announcing or more concretely chat peers do not announce themselves into dht. Joining is possible only with direct friend invite.
* checkInvites: `[True, False]`. Check if the peer has legit invite, i.e. the peer was invited by legit peer (backtracking!).
* isModerated: `[True, False]`. Allows having ops and using ban/unbun, silence certs.
* isCertChainTrimmed: `[True, False]`. Defines whether we trim certificates chain or not. It might be important to track down invites chain.
* isParoled: `[True, False]`. Ask the password upon receiving invite request.
