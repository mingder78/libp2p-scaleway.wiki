**If you can provide a fix privateKey: value in the createLibp2p options, you can control a static peerId.**
**for example to use as a relay in public as a bootstrap node, you want to keep the peerId always the same.**

* you need to create a private key
* you need to save it in local, localstorage for browser app, secure key in file for node.js
* re-use the private key to generate a private key for libp2p peer.

[https://github.com/Strernd/libp2p-example/blob/master/src/createNode.ts](https://github.com/Strernd/libp2p-example/blob/master/src/createNode.ts) <- a good reference to save in a file. but libp2p version is too old.

* createNode.ts (where keyType can be 'Ed25519', 'rsa')
```
export async function createPeerId(filename: string) {
  const id = ((await PeerId.create({
    bits: 2048,
    keyType: "rsa",
  } as any)) as unknown) as PeerId;
  fs.writeFileSync(filename, JSON.stringify(id.toJSON()));
}

```

* generateNode.ts
```
import { createPeerId } from "./createNode";

const fileAdd = process.env.FILEADD;
const filename = `./peerId${fileAdd}.json`;

createPeerId(filename);
```
## example

### to get a fixed peerId
```
const peerId = await getPeerId();
```

### the options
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

### the getPeerId() function

```
import { peerIdFromString } from '@libp2p/peer-id'

export async function getPeerId() {
const peer = peerIdFromString('k51qzi5uqu5dkwkqm42v9j9kqcam2jiuvloi16g72i4i4amoo2m8u3ol3mqu6s')
//await savePeerId(peer)

  const libp2pGeneratedPrivateKey = await generateKeyPair('Ed25519')
console.log(libp2pGeneratedPrivateKey)
const    privateKey = encodePrivateKey(libp2pGeneratedPrivateKey)
    console.log(privateKey)
// await fs.writeFile('peer-ok.json', privateKey)

 // console.log('✅ Saved key to peer-ok.json')

const data = await fs.readFile('peer-ok.json', 'utf8')
console.log(data)
const original = decodePrivateKey(data)
console.log(original)
	return original;
}
```

### how to savePeerId() as a file

```
export async function savePeerId(peerId, filePath = 'peer-id.json') {
console.log(peerId)
  const proto = privateKeyToProtobuf(peerId.privKey) // Uint8Array
  const output = {
    id: peerId.toString(),                     // base58 string
    type: 'Ed25519',
    privateKey: Buffer.from(proto).toString('base64'),
    publicKey: Buffer.from(peerId.pubKey.bytes).toString('base64')
  }

  await fs.writeFile(filePath, JSON.stringify(output, null, 2))
  console.log('✅ PeerId saved to', filePath)
}
```