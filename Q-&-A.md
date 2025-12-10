# Q1. dist/esm/lib/node-datachannel.mjs not found

```
$ bun run --hot index.ts
error: Cannot find module '../../../build/Release/node_datachannel.node' from '/private/tmp/x/node/node_modules/@ipshipyard/node-datachannel/dist/esm/lib/node-datachannel.mjs'
```

## A1. solution
add following line in your package.json

```
  "trustedDependencies": [
    "node-datachannel",
  ],
```
and then, **rm -r node_modules** and **bun i** again
