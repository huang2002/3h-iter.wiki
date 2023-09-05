# iter2fn

```ts
/**
 * Create a function that returns value from the given iterable object
 * each time the function is invoked; when iteration is done, it returns
 * specific stop value instead.
 */
const iter2fn: <T, U, TNext = unknown>(iterable: Iterable<T>, stopValue: U) => (...args: [] | [TNext]) => T | U;
```
