[https://www.npmjs.com/package/test-ipfs-example](https://www.npmjs.com/package/test-ipfs-example)


* Good browser test example from js-libp2p-example-webrtc-private-to-public (js-libp2p-examples)


```
import { spawn } from 'child_process'
import { multiaddr } from '@multiformats/multiaddr'
import { WebRTCDirect } from '@multiformats/multiaddr-matcher'
import { setup, expect } from 'test-ipfs-example/browser'

// Setup
const test = setup()

async function spawnServer () {
  const server = spawn('node', [
    'server.js'
  ], {
    cwd: '.',
    killSignal: 'SIGINT'
  })
  const serverAddr = await (new Promise(resolve => {
    server.stdout.on('data', (data) => {
      data.toString().split('\n')
        .map(line => line.trim())
        .forEach(line => {
          try {
            if (WebRTCDirect.matches(multiaddr(line))) {
              resolve(line)
            }
          } catch {}
        })
    })
  }))
  return { server, serverAddr }
}

test.describe('connect private to public node', () => {
  // DOM
  const connectBtn = '#connect'
  const connectAddr = '#peer'
  const messageInput = '#message'
  const sendBtn = '#send'
  const output = '#output'

  let server
  let serverAddr

  // eslint-disable-next-line no-empty-pattern
  test.beforeAll(async ({ }, testInfo) => {
    testInfo.setTimeout(5 * 60_000)
    const s = await spawnServer()
    server = s.server
    serverAddr = s.serverAddr
  }, {})

  test.afterAll(() => {
    server.kill('SIGINT')
  })

  test.beforeEach(async ({ servers, page }) => {
    await page.goto(servers[0].url)
  })

  test('should connect to a private node over webrtc', async ({ page }) => {
    const message = 'hello'

    // add the go libp2p multiaddress to the input field and submit
    await page.fill(connectAddr, serverAddr)
    await page.click(connectBtn)

    // send the relay message to the go libp2p server
    await page.fill(messageInput, message)
    await page.click(sendBtn)

    await page.waitForSelector('#output:has(div)')

    // Expected output:
    //
    // Dialing '${serverAddr}'
    // Peer connected '${serverAddr}'
    // Sending message '${message}'
    // Received message '${message}'

    await expect(page.locator(output)).toContainText(`Dialing '${serverAddr}'`)
    await expect(page.locator(output)).toContainText(`Peer connected '${serverAddr}'`)

    await expect(page.locator(output)).toContainText(`Sending message '${message}'`)
    await expect(page.locator(output)).toContainText(`Received message '${message}'`)
  })
})

```

* node test
```
import { waitForOutput } from 'test-ipfs-example/node'

await waitForOutput('the output to expect', 'path/to/example.js')
```
Run it from your package.json
```
{
  "scripts": {
    "test": "test-node-example ./my-test.spec.js"
  }
}
```

* simple browser test

```
import { setup, expect } from 'test-ipfs-example/browser'

const test = setup({
  // optionally configure server(s) - if omitted one will be created listening
  // on a random high port that serves the contents of the `dist` folder in
  // the root of the example
  servers: [{
    port: 0,
    host: '127.0.0.1',
    path: 'dist'
  }]
})

test.describe('test a browser app', () => {
  test.beforeEach(async ({ servers, page }) => {
    await page.goto(servers[0].url)
  })

  test('should have browser success', async ({ page }) => {
    // make some playwright assertions here
    await page.waitForSelector('#app')
    const connections = await page.textContent('#app')
    expect(connections).toContain('hello world')
  })
})
```
Run it from your package.json
```
{
  "scripts": {
    "test": "test-browser-example ./my-test.spec.js"
  }
}
```