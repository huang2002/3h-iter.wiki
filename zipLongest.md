# zipLongest

```ts
/**
 * Create an iterable object that yields pairs of values from
 * the given iterable objects and stops when the longest one stops.
 * @example
 * ```js
 * [...Iter.zipLongest([0, 1, 2], 'ab', '-')]
 * // -> [[0, 'a'], [1, 'b'], [2, '-']]
 * ```
 */
const zipLongest: <T>(iterableA: Iterable<T>, iterableB: Iterable<T>, fillValue: T) => ZipLongest<T>;

/**
 * An iterable object that yields pairs of values from
 * the given iterable objects and stops when the longest one stops.
 */
class ZipLongest<T> implements Iterable<readonly [T, T]> {
    /**
     * Constructor of {@link ZipLongest}.
     */
    constructor(iterableA: Iterable<T>, iterableB: Iterable<T>, fillValue: T);
    /**
     * First iterable.
     */
    readonly iterableA: Iterable<T>;
    /**
     * Second iterable.
     */
    readonly iterableB: Iterable<T>;
    /**
     * The value that is used as placeholders
     * for early-stopped iterables.
     */
    readonly fillValue: T;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<readonly [T, T]>;
}
```
