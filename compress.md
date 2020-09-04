# compress

```ts
/**
 * Get a new iterable object that filters the given data
 * according to the selectors
 * @example
 * ```js
 * [...Iter.compress([0, 1, 2], [true, false, true])]
 * // -> [0, 2]
 * ```
 */const compress: <T>(data: Iterable<T>, selectors: Iterable<boolean>) => Compress<T>;
class Compress<T> implements Iterable<T> {
    readonly data: Iterable<T>;
    readonly selectors: Iterable<boolean>;
    constructor(data: Iterable<T>, selectors: Iterable<boolean>);
    [Symbol.iterator](): Iterator<T>;
}
```
