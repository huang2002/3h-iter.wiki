# fn2iter

```ts
/**
 * Create an iterable object that contains the value from
 * the given function; iteration is done when the function
 * returns specific stop value.
 */
const fn2iter: <T, U, TNext>(fn: (...args: [] | [TNext]) => T | U, stopValue: U) => Iterable<T>;
```
