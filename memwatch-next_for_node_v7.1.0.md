# Use ```memwatch-next``` for Memory Check
----

## Environments Setup (for NodeJS v7.1.0)

- `npm install memwatch-next`

## Usage

### Require

- `_mw = require('memwatch-next');`

### Events

- Regist following events as needed:
    - `'leak'`: Activated if heap grows for 5 consecutive `gc`
        - `memwatch.on('leak', function(info) { ... });`
    - `'stats'`: Activated by `gc`
        - `memwatch.on('stats', function(stats) { ... });`

### Finding (Possible) Leakage

- Use `memwatch-next.HeapDiff()`:

```js
// Take first snapshot 
var hd = new memwatch.HeapDiff();
 
// do some things ... 
 
// Take the second snapshot and compute the diff 
var diff = hd.end();
```


## Example

### Sample Code

```nodejs
'use strict'
const _mw = require('memwatch-next');
const _util = require('util');

function LeakingClass() {
}

var leaks = [];

let hd = null;
_mw.on('leak', (info) => {
  console.log('memwatch::leak');
  console.error(info);
  if (!hd) {
    hd = new _mw.HeapDiff();
  } else {
    const diff = hd.end();
    console.error(_util.inspect(diff, true, null));
    hd = null;
  }
});

/*
_mw.on('stats', (stats) => {
  console.log('memwatch::stats');
  console.error(_util.inspect(stats, true, null));
});
*/

setInterval(function() {
  for (var i = 0; i < 100; i++) {
    leaks.push(new LeakingClass);
  }

  console.error('Leaks: %d', leaks.length);
  global.gc();
}, 1000);

```

### Sample Result

![Sample Result](img/memwatch-next-sample-result.png)

# Reference:

- [memwatch-next](https://www.npmjs.com/package/memwatch-next)