# chain

```ts
/**
 * Create a new iterable object that concats the given ones.
 * @example
 * ```js
 * [...Iter.chain([0, 1], [2, 3])]
 * // -> [0, 1, 2, 3]
 * ```
 */
const chain: <T>(...iterables: readonly Iterable<T>[]) => Chain<T>;

/**
 * An iterable object that concats the given ones.
 */
class Chain<T> implements Iterable<T> {
    /**
     * Constructor of {@link Chain}.
     */
    constructor(...iterables: readonly Iterable<T>[]);
    /**
     * Received iterables.
     */
    readonly iterables: readonly Iterable<T>[];
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<T, undefined, undefined>;
}
```
