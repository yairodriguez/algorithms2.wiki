## Utils
Set of functions that you can use to access the elements of an array or manipulate it.

Thing | Number
--- | ---
Version | 1.0.0
Since | 1.0.0
Author | Yair Rodriguez
License | MIT

### Arrays.Utils.copy(old)

Make an array deep copy, so that each of the original array’s elements is actually copied to the new array’s elements.

Name | Type | Description
--- | --- | ---
old | `Array` | The array which is going to be copied.

**Example:**
```js
export const copy = old => {
  let value = [];

  for (let i = 0; i <= old.length; ++i) {
    value[i] = old[i];
  }

  return value;
};
```

Copyright © 2016 Yair Rodriguez.