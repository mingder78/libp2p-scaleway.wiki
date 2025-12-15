Welcome to the libp2p wiki!
# relay does not involve peer discovery
* relay is relay, bootstrap is bootstrap
* node don't have to be route with relay, but browsers does!!

# node discovery or peer discovery
* same local network or virtual network (like using zerotier), same subnet. you can simply use '@libp2p/mdns' (MDNS)
* for real internet (some node behind firewall)
* can use pubsub
---
## when a bootstrap is needed
* Scenario | Bootstrap needed?
-- | --
* Same local network (mDNS) | ❌ No
* Internet / WAN | ✅ Yes (or equivalent)
* PubSub-only | ❌ Impossible
* DHT-based | ✅ Needs initial peers

</body></html>
-- | --
Same local network (mDNS) | ❌ No
Internet / WAN | ✅ Yes (or equivalent)
PubSub-only | ❌ Impossible
DHT-based | ✅ Needs initial peers

</div></div>

## peer discovery using pubsub
[https://chatgpt.com/s/t_693feb55981c8191b42673ca59ee512a](https://chatgpt.com/s/t_693feb55981c8191b42673ca59ee512a) <-- AI assistance.
```
import { floodsub } from '@libp2p/floodsub'
import { pubsubPeerDiscovery } from '@libp2p/pubsub-peer-discovery'

... // in libp2p options
    peerDiscovery: [
      pubsubPeerDiscovery({
        interval: 1000
      })
    ],

    services: {
      pubsub: floodsub(),
...
const topic = 'news'

anyPeer.addEventListener('peer:discovery', (evt) => {
  const peer = evt.detail
  console.log(`Peer ${node1.peerId.toString()} discovered: ${peer.id.toString()}`)

  node1.services.pubsub.subscribe(topic)
  node1.services.pubsub.addEventListener('message', (evt) => {
  if (evt.detail.topic !== topic) return
  console.log(`node1 received: ${uint8ArrayToString(evt.detail.data)} on topic ${evt.detail.topic}`)
})
})

```

## mdns (multicast DNS)
```
import { noise } from '@chainsafe/libp2p-noise'
import { yamux } from '@chainsafe/libp2p-yamux'
import { mdns } from '@libp2p/mdns'
import { tcp } from '@libp2p/tcp'
import { createLibp2p } from 'libp2p'

const createNode = async () => {
  const node = await createLibp2p({
    addresses: {
      listen: ['/ip4/0.0.0.0/tcp/0']
    },
    transports: [
      tcp()
    ],
    streamMuxers: [
      yamux()
    ],
    connectionEncrypters: [
      noise()
    ],
    peerDiscovery: [
      mdns({
        interval: 20e3
      })
    ]
  })

  return node
}

;(async () => {
  const [node1, node2] = await Promise.all([
    createNode(),
    createNode()
  ])

  node1.addEventListener('peer:discovery', (evt) => console.log('Discovered:', evt.detail.id.toString()))
  node2.addEventListener('peer:discovery', (evt) => console.log('Discovered:', evt.detail.id.toString()))
})()
```
