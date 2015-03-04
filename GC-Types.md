We cannot physically force people to do something in a distibuted chat. It means, if we want to ban someone, we need to ask everybody to stop talking to and receiving messages from banned user. The same applies to different chat types: As long as majority follows the rules, the chat is of certain type.

The chat rules should be stored in the **chat manifest** and distributed among everybody, e.g. peers should receive the chat manifest when joining for the first time. The chat manifest should be signed with the *chatid* (timestamp must be included), so nobody can change it.

**Chat Manifest**

* accessType: `[Private, Public]`. Private means we do not allow to join via announcing, or more concretely, chat peers do not announce themselves into dht. Joining is possible only with direct friend invite.
* checkInvites: `[True, False]`. Check if the peer has legit invite, i.e. the peer was invited by legit peer (backtracking!).
* isModerated: `[True, False]`. Allows having ops and using ban/unban, silence certs.
* isCertChainTrimmed: `[True, False]`. Defines whether we trim certificate chain or not. It might be important to track down invites chain.
* isParoled: `[True, False]`. Requires a password to join.
* maxPeers: `[integer]`. Sets a maximum peer count for the group.

So, based on the **chat manifest**, it is easy to suggest following widespread chat types:

**Total Anarchy Chat**

* accessType: Public
* checkInvites: False
* isModerated: False
* isCertChainTrimmed: False (we don't give a fuck about cert chain)
* isParoled: False

**IRC Like Chat**

* accessType: Public
* checkInvites: False
* isModerated: True
* isCertChainTrimmed: True
* isParoled: False

**Important issues**

Having **peerid** temporary or permanent is up to user. Permanent **peerid** in public chats potentially make you trackable, i.e. some dht node might gather info about your different ip addresses. However, the chances are still small, because you need to announces yourself to the same node (which must happen to be malicious!) every time. Nevertheless, having a permanent **peerid** in private chats is desirable (we can also consider real **toxid** in such a case).

For simplicity, **chat manifest** should be permanent. If you want to change it - just create new chat. What if founder went crazy and wants to change the chat manifest? He created new manifest with timestamp, which points out to earlier date and started to invite new peers (which don't know anything about previous manifest). In case the new manifest is more strict than precious one - we don't have a problem at all, oldfags ignores new manifest and act under old manifest without any troubles. In the opposite case when new manifest is less strict it might create troubles, cause new peers won't listen to the rules. So we advice to create a new chat (or maybe someone will compe up with a better solution).