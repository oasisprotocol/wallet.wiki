## switch to nexus.prd API

```js
javascript:
if (!(['http://localhost:1234', 'https://explorer.oasis.io', 'https://explorer.stg.oasis.io', 'https://explorer.dev.oasis.io'].includes(location.origin) || location.origin.endsWith('.oasis-explorer.pages.dev'))) throw 'must click while on e.g. https://explorer.oasis.io';
newTab = window.open(location.href, '_blank');
origOpen = newTab.XMLHttpRequest.prototype.open;
newTab.XMLHttpRequest.prototype.open = function () {
  arguments[1] = arguments[1]
    .replace('https://nexus.oasis.io/v1/', 'https://nexus.prd.oasis.io/v1/')
    .replace('https://testnet.nexus.oasis.io/v1/', 'https://testnet.nexus.prd.oasis.io/v1/');
  return origOpen.apply(this, arguments);
};
```

