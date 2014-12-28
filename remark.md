Welcome to the toxcore wiki!

Is this code still beiong worked on??


the following is just a temporary note for consideration in case development goes on.
To be removed after it was accepted or rejected.

IMHO, the new groupchats should be as flexible as possible. I.e. not necesarily all groupchats have moderators, but they can have. So unlike now, operators are not impossible, but neither mandatory, such that totally opless groupchats with the option for every user to mute other group memeber's audio for them locally and to ignore their text messages are possible too. Both are LOCAL decisions by each user for their OWN user experience, not for others. These options should also exist in non-anarchic chats. So that if an op does not mute one member's audio or /mute his text, I can still /ignore that user locally if I'm not pleased by his contributions.


On 
https://github.com/Quoturnix/ProjectTox-Core/wiki/Group-Chat
you write about the founder's key: "the public part of which is considered the chatid. ",
and further down "[...] which potentially gives us possibility to move towards less founder-oriented model."  I suggest not using the founder's key as chatid, but a hash of the unchangeable chat manifest.

The manifest would be the chat, i.e. all decisive characteristics of the chat are store in the manifest. It only contains unchanging propperties. If the chat is moderated, its founder's long time pubkey would be in the manifest. If it is anarchic, no founder would be present at all. So that in a popular anarchic channel the founder cannot later change his mind and take over the anarchic channel anymore. Anarchic is anarchic and remains so. Therefore no founder at all. chatid = hash of chat manifest. This would guarantee the possibility of founderless groupchats. And still it would be equally possible to have founders and operators. You lookup a peer being in the chat with a certain chat id and simply get the manifest from him. If he tampers with it, its cryptographic hash does not match the chat id, and the peers and manifest are discarded. Otherwise manifest is read and client acts accordingly; like eg. requesting list of operators (checks it since those need to be signed by founder or other operator/moderator/admin) and then request from those lists of banned peers etc.
All properties that can change should be done with different certificates signed by the founder or by op's who in turn got approved by founder (and who can also be revoked - then all op actions from a revoked op would be ignored by the other users' clients).

Apart from operators and (GUARANTEED PERMANENTLY) operatorless chats, there should also be the possibility to pm single group members and to send them a friend request (for convenience automated through pm). 
