# Idea 1
**Jfreegman's very rough, high level design plan that's basically like simple TCP**

All peer broadcasts containing important information (e.g. messages, nick changes, but not pings) have an ID attached to them. The ID starts at 0 and increments with each message.

All peers store these broadcasts in a queue until they receive an ack for the given broadcast from each peer in the group (or some timeout value is reached, which should be equivalent to a ping timeout).

When Alice receives a broadcast from Bob she checks the ID (new_id) against the last acked ID (prev_id) from Bob.

If new_id < prev_id + 1 we discard the packet as it's a duplicate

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

First of all we should define different kinds of information circulating in the chat:

1. **Messages**. High frequency. Time dependant (should be lined up properly). Obtaining missing messages (due to packet loss, being offline etc) is highly desirable.

2. **Certificates (ban, op/unop, silence)**. Low frequency. Everybody has to have it, however, time lag might be not so critical as in #1 case.

3. **New members**. Includes log ins and first join. Medium frequency.

4. **A/V**. Let's save it for later.

5. **Pings**. Very high frequency.

Second, how can the packets be routed inside group chat?

1. Send message to one peer only.

2. Send to all peers.

3. Send to close peers (close peers resend message to their close peers).

4. Some other sophisticated routing (e.g. based on trust chain).

Third, how can we insure packets delivering:

1. Resend packets until we get ack.

2. Sync periodically with someone (it can be any peer).


