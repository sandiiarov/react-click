# React Click

Handle outside click with render-props comoponent

```javascript
import ReactClick from './src';

<ReactClick onClickOutside={() => console.log('clicked outside')}>
  {({ ref, active }) => <div ref={ref}>{active ? 'on' : 'off'}</div>}
</ReactClick>;
```

## TODO

- [ ] - Add tests
- [ ] - Publish package

---

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)
