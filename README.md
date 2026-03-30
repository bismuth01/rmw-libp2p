# Ros Middleware with Libp2p

ROS middleware which replaces DDS with Libp2p based peer-to-peer communication.

## Disadvantages of DDS

- Assumes almost reliable and stable network.
- Faces problems when home interface crashes.
- Depends on centralised sources to expose network.
- Connecting outside of a network is hard.

## Why Libp2p ?

With Libp2p, nodes can be discoverable in a decentralised manner and can be found using DHT. Peer ID of a node stays the same and is discoverable through different networks, and network can be switched easily when needed.
Nodes on a decentralised network can be efficiently delivered messages using GossipSub and for direct communication, QUIC can be used to establish a connection.

## What opportunities does this open ?

Any kind of publisher subscriber architecture can be enabled through it and it also makes it very easy to enable DePIN infrastructure. The possibilities include open network robotics, agent communicaton and physical world interaction using agents.