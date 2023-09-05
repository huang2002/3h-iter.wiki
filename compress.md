# compress

```ts
/**
 * Get a new iterable object that filters the given data
 * according to the selectors.
 * @example
 * ```js
 * [...Iter.compress([0, 1, 2], [true, false, true])]
 * // -> [0, 2]
 * ```
 */
const compress: <T>(data: Iterable<T>, selectors: Iterable<boolean>) => Compress<T>;

/**
 * An iterable object that filters the given data
 * according to the selectors.
 */
class Compress<T> implements Iterable<T> {
    /**
     * Constructor of {@link Compress}.
     */
    constructor(data: Iterable<T>, selectors: Iterable<boolean>);
    /**
     * Original iterable.
     */
    readonly data: Iterable<T>;
    /**
     * Selector iterable.
     */
    readonly selectors: Iterable<boolean>;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<T, undefined, undefined>;
}
```
