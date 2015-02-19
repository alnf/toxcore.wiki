## Introduction

Exchange information types in GC:

*  **Messages**. 'GP_BROADCAST -> [GM_PLAIN_MESSAGE, GM_STATUS, ..]'. Includes different kinds of plain messages: text, topic change, nick change etc. Frequency: from ~1 sec up to hours/days. Time dependent, therefore should be lined up properly (however ~2 seconds lag is acceptable). Lossless: obtaining missing messages due to packet loss is highly desirable.
* **Certificates**. 'GP_BROADCAST -> [GM_ACTION_MESSAGE, GM_OP_CERTIFICATE]'. Types: ban, op/unop, silence. Frequency: from ~1 hour up to days. Lossless: certs must be distributed among everybody, however the time lag is not as critical as in #1. 
* **New members**. 'GP_NEW_PEER, GP_INVITE_RESPONSE'. Frequency: from ~1 min up to days. Lossless: but we must prevent spamming with new members packets.
* **A/V**. Lossy by nature.
* **Pings**. 'GP_PING'. Frequency is ~1 min. Used to determine peers time out and sync status, don't have to be lossless.
* **Sync**. 'GP_SYNC_REQUEST, GP_SYNC_RESPONSE'. Exchange all chat info (might be differentiated into several sync types in the future). Frequency: ~10 min or when joining the chat. Lossless.


## Simple lossless UDP (no congestion control)

All group packets contain a message_id (64-bit unsigned int) in byte positions 1-8 of the encrypted portion of the packet, which is added in the wrap_group_packet() function. Message_id's are unique between peer connections, meaning peer1 & peer2 will have a separate sequence than peer1 & peer3. The ID starts at 1 and increments with each new message. 

There are two types of group packets, lossy and lossless, which are treated differently in the group packet handler. The lossless packet types are: `GP_BROADCAST, GP_SYNC_RESPONSE, GP_SYNC_REQUEST, GP_NEW_PEER, GP_INVITE_RESPONSE.`

### Receiving
When a peer receives a lossless packet, the packet is first unwrapped/decrypted, then a call to gcc_handle_recv_message() is made.[1] This function compares the message_id of the packet to the message_id that the peer expected according to its current sequence and decides how it should be handled:

* If the packet's message_id is a lower value than the expected message_id, the packet is discarded as a duplicate and an ack is sent back to the sender containing the received packet's message_id and a null value in the expected_id field (this is necessary because acks are lossy and therefore our first ack may have been lost).

* If the message is a higher value than the expected message_id, this indicates that the peer has missed one or more packets from the sender. Therefore the function add_to_ary() will store the packet in the sender's inbound packet array (recv_ary).[2] An ack is then sent back to the sender containing the received packet's message_id and the message_id that we expected to get. The packet is not handled.

* If the message is in correct sequence, an ack is sent back to the sender containing the received packet's message_id and a null value in the expected_id field. The packet is then immediately handled, and a call to gcc_check_recv_ary() is made. This function checks the peer's recv_ary() and handles any previously stored packets that now follow the correct sequence.

### Sending/Re-sending
When a peer sends a lossless packet with the send_lossless_group_packet() function the packet is first wrapped/encrypted, then a call to gcc_add_send_ary() is made. This function stores the encrypted packet with the add_to_ary() function in the specified peer's outbound packet array (send_ary).[2] The packet is then sent to the recipient.

When a peer receives a message ack, the packet with the ack's message_id is removed from send_ary. If the ack contains a non-null value in the expected_id field, the peer will attempt to re-send the packet with the expected_id.

In addition, the function gcc_resend_packets() is called many times per second from the do_gc loop. This function attempts to resend packets in the send_ary in intervals of powers of 2. For example, it will attempt to resend a packet after 1 second, 2, 4, 8, 16, 32 etc. until either the packet receives an ack, or the peer times out.


[1] An exception is made for "handshake" packets that you receive from new peers.

[2] The array index for packets stored with add_to_ary() will be the message_id modulo the size of the buffer.

# Idea 2
**aln's very rough, but definitely much inferior to previous one :D**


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