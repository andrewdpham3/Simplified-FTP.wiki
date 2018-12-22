**Rundown**:

2 Channels: Control and Data

Connect with typical tcp: opening socket, listening.

Client sends: 'g','p','l', or 'q'

if they say get, read file name until ;

**Class Questions**: 

What kinds of messages will be exchanged across the control channel?

How should the otherside respond to the messages?

What sizes/formats will the messages have?

What message exchanges have to take place in order to setup a file transfer channel?

How will the receiving side know when to start/stop receiving the file?

How to avoid overflowing TCP buffers?

You may want to use diagrams to model your protocol.