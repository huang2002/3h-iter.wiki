# slice

```ts
/**
 * Similar to `Array.prototype.slice`,
 * but operates on iterable objects.
 * @example
 * ```js
 * const range = Iter.range(0, 10)
 * [...Iter.slice(range, 1, 4)]
 * // -> [1, 2, 3]
 * ```
 */
const slice: <T>(iterable: Iterable<T>, start?: number, stop?: number) => Slice<T>;

/**
 * An iterable object that slices the given one.
 */
class Slice<T> implements Iterable<T> {
    /**
     * Constructor of {@link Slice}. \
     * Default start: `0`. \
     * Default stop: `Infinity`.
     */
    constructor(iterable: Iterable<T>, start?: number, stop?: number);
    /**
     * Original iterable.
     */
    readonly iterable: Iterable<T>;
    /**
     * Start index.
     */
    readonly start: number;
    /**
     * End index.
     */
    readonly stop: number;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<T, undefined, undefined>;
}
```
