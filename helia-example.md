[https://github.com/ipfs/helia/blob/b2257d4fe6cf6cc524733340b380e3f5c773183f/packages/helia/src/index.ts](https://github.com/ipfs/helia/blob/b2257d4fe6cf6cc524733340b380e3f5c773183f/packages/helia/src/index.ts)

```typescript
import { createHelia } from 'helia'
import { unixfs } from '@helia/unixfs'
import { CID } from 'multiformats/cid'

const helia = await createHelia()

const fs = unixfs(helia)
fs.cat(CID.parse('bafyFoo'))
```
