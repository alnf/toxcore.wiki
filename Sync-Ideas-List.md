# Idea 1
**Jfreegman's very rough, high level design plan that's basically like simple TCP**

All peer broadcasts containing important information (e.g. messages, nick changes, but not pings) have an ID attached to them. The ID starts at 0 and increments with each message.

All peers store these broadcasts in a queue until they receive an ack for the given broadcast from each peer in the group (or some timeout value is reached, which should be equivalent to a ping timeout).

When Alice receives a broadcast from Bob she checks the ID (new_id) against the last acked ID (prev_id) from Bob.

If new_id < prev_id + 1 we discard the packet because we are guaranteed to have already acked it. However we still need to send another ack because our previous ack may have been lost.

If new_id > prev_id + 1 this indicates that we missed one or more broadcasts from Bob. Therefore we store the current message in a queue instead of processing and acking it, and wait for Bob to rebroadcast the missed messages.

Bob notices that he didn't get an ack from Alice after some interval and re-sends the packet to her. The interval will double in time each send attempt to conserve bandwidth.

Peers should treat rebroadcasts as normal packets (both when sending and receiving). However this means that peers must check their inbound queues after every broadcast they receive because simply getting the correct ID does not indicate that we're caught up.

Example:

`rcv 0, ack 0`

`rcv 1, ack 1`

`rcv 3, que 3`

`rcv 4, que 4`

`rcv 2 (re-broadcast), ack 2`

At this point alice has 3 and 4 in queue even though she has acked 0 1 and the re-broadcast of 2. She must now de-queue any messages (in order) which continue the sequence after 2 until either the queue is empty, or the sequence is broken.

### Problems
* How do we deal with large amounts of spam filling the queues up? Dynamically allocate them or discard packets after a point?

* This would ensure that each individual peer's broadcasts are processed in the correct order, but not the overall group's. Because of the fact that broadcast ID's are independent of the group, you may receive Alice's broadcast before Bob's even though Bob sent his first (which got dropped).

# Idea 2
**aln's very rough, but definitely much better than previous one :D**

Exchange information types in gc:

1. **Messages**. Upper threshold: appears each ~1 seconds. Lower threshold: hours or even days. Time dependent (should be lined up properly, however ~2 seconds lag could be acceptable). Obtaining missing messages (due to packet loss, being offline etc) is highly desirable.

2. **Certificates (ban, op/unop, silence)**. Upper threshold: appears each ~1 hour. Lower threshold: days. Certs must to be distributed among everybody, however time lag is not as critical as in #1. 

3. **New members**. Upper threshold: appears each ~1 min. Lower threshold: days.

4. **A/V**. Let's save it for later.

5. **Pings**. Depends on the purpose, however average frequency is ~1 min.

Possible routing strategies:

1. Send message to one peer only (aka PM).

2. Send to all peers.

3. Send to close peers (close peers resend message to their close peers).

4. Some other sophisticated routing (e.g. based on trust chain).

Packets delivering strategies:

1. Resend packets until we get ack.

2. Sync periodically with someone (it can be any peer).

Main point is that for different information types we should probably execute different routing/delivering strategies.

**So, the rough model.**

**Pings:** every 1 minute. Ping request and response contain last sync time, last message id of the peer (or rather last message time).

**Sync:** the process of obtaining not frequent information types, e.g. peers list (optionally we can ask for last N messages)

Anton wants to join the chat. He has two different ways: announcing or direct invite from the friend (esp important for closed chats). Basically, he needs a person, who will introduce him into the chat.

Marichka is an introducer. She is the first one who gives Anton all info she knows about the chat: peers list with all the certificates, ip addresses and so on. She then adds Anton to her peer list and changes her sync time to T. Anton sync time is also T now.

Anton starts to ping every peer in the chat. Meanwhile Marichka continues to ping as usual.

**Pings.** Peers receive pings from Marichka and Anton, where sync time T is bigger than theirs. Moreover, Anton is new peer, identity of which hasn't been unverified yet. They add Anton: his ID, ip address, sync time. In case of civilized chats they add Anton as unverified peer and start sending messages only after obtaining invite cert by sync procedure (however, it can be more flexible, you may choose if you want to send messages to unverified peer). In anarchy chat they add Anton and can start messaging right away. They also update information about Marichka, namely her sync time.

**Sync procedure.** Every 10 minutes (or more) each peer choose 2 random peers with sync time > his own sync time and send sync request. He then updates his own information about the chat if founds anything new (new peers, certs). Apart from that there is sync message procedure, where you ask particular peer to send his N last messages, however, such sync is on demand procedure.

**Messaging.** Anton sends message by sending packets to all the peers with message id. He waits for ack and resend message 2 times if there is no ack. If still no ack from some peers - those peers should be marked as offline (we don't have to wait for ping). At the same time, if peers receive ping from Anton, where Anton's last message ID is bigger than peers' one, they initiate sync message procedure, i.e. ask Anton to send N last messages.

**Custom Messaging.** It is mostly send certificate messages. E.g. Anton just joined the chat. He wants to distribute his invite cert (in case of strictly regulated chats), so everybody can start sending messages to him. He also send this to all peers. However, in this case I would rather do not care about delivering (or at least resend the message only once), cause peers will get Anton's cert by sync procedure anyway.

We should not queue messages we get from peers in order to line up them properly. It should be done on the client level. However, queuing messages while sending (in order to resend messages with no ack) is ok.

