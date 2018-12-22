## Overview

- 2 Channels: Control and Data
- Connect with typical TCP: opening socket, listening.
- Two sets of messages: client->server (client messages) and server->client(server messages)

## Client Messages (Received by server)
- Client sends one of `g`,`p`,`l`, or `q`
- Make control decision on first byte
- `g` and `p` open a separate data channel

#### Get
Syntax: `g <filename>;`

#### Put
TODO: how to specify port for control channel

## Server Messages (Received by client)
- `uc`: Unknown Command; the client sent an incorrect command to the server
- `uf`: Unknown File; the client referred to a file that does not exist in the server directory
- `ff <filename>`: File Follows; the server is sending a file on the data channel called `filename`

## Class Questions

What kinds of messages will be exchanged across the control channel?

How should the otherside respond to the messages?

What sizes/formats will the messages have?

What message exchanges have to take place in order to setup a file transfer channel?

How will the receiving side know when to start/stop receiving the file?

How to avoid overflowing TCP buffers?

You may want to use diagrams to model your protocol.