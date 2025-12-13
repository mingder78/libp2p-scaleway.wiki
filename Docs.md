* uint8arrays [https://socket.dev/npm/package/uint8arrays](https://socket.dev/npm/package/uint8arrays)
* execa [https://socket.dev/npm/package/execa](https://socket.dev/npm/package/execa)
* p-defer [https://socket.dev/npm/package/p-defer](https://socket.dev/npm/package/p-defer)
```
import pDefer from 'p-defer';

function delay(milliseconds) {
	const deferred = pDefer();
	setTimeout(deferred.resolve, milliseconds, '🦄');
	return deferred.promise;
}

console.log(await delay(100));
//=> '🦄'
```
or
* p-lazy [https://github.com/sindresorhus/p-lazy](https://github.com/sindresorhus/p-lazy)
```
import PLazy from 'p-lazy';

const lazyPromise = new PLazy(resolve => {
	someHeavyOperation(resolve);
});

// `someHeavyOperation` is not yet called

await doSomethingFun;

// `someHeavyOperation` is called
console.log(await lazyPromise);
```