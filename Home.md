Welcome to the algorithms2 wiki!

```js
export const copy = old => {
  let value = [];

  for (let i = 0; i <= old.length; ++i) {
    value[i] = old[i];
  }

  return value;
};
```