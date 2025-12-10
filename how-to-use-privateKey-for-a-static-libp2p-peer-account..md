**If you can provide a fix privateKey: value in the createLibp2p options, you can control a static peerId.**
**for example to use as a relay in public as a bootstrap node, you want to keep the peerId always the same.**

* you need to create a private key
* you need to save it in local, localstorage for browser app, secure key in file for node.js
* re-use the private key to generate a private key for libp2p peer.

### example
```
const node = await createLibp2p({
    privateKey: peerId,
    addresses: {
      listen: [
        '/ip6/::/tcp/9001/ws',         // IPv6 WebSocket
        '/ip6/::/tcp/9002',
      ],
      announce: [
        '/dns6/14490944-bced-4f7a-90d0-5469826d6d01.pub.instances.scw.cloud/tcp/443/wss/p2p/12D3KooW9scFmH8UkU39qG5WKWY5WW3MRTERUqLPCoqLQ1oAPpS4'
      ]
    },
    transports: [
      webSockets(),
      tcp(),
    ],
    connectionEncrypters: [noise()],
    streamMuxers: [yamux()],
    services: {
      identify: identify(),
      autoNat: autoNAT(),
      relay: circuitRelayServer(),
      pubsub: gossipsub(
        {
          allowPublishToZeroPeers: true // Example option
        }
      ),
    },
  })

```