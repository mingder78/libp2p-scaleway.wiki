# what is a bootstrap

```A bootstrap peer is just a normal libp2p node that:

has a stable, known multiaddr

is always online

accepts incoming connections

usually runs:

- Identify

- DHT

- (often) Relay
```

---
```
does NOT act as a message hub

A bootstrap peer is not a server, not a coordinator, and not special at protocol level.
```