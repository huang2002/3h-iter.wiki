# zipLongest

```ts
/**
 * Create an iterable object that yields tuples of values from
 * the given iterable objects and stops when the longest one stops.
 * @example
 * ```js
 * [...Iter.zipLongest([0, 1, 2], 'ab', '-')]
 * // -> [[0, 'a'], [1, 'b'], [2, '-']]
 * ```
 */
const zipLongest: <T extends readonly unknown[], TFill>(iterables: ToIterables<T>, fillValue: TFill) => ZipLongest<T, TFill>;

/**
 * An iterable object that yields tuples of values from
 * the given iterable objects and stops when the longest one stops.
 */
class ZipLongest<T extends readonly unknown[], TFill> implements Iterable<MixinMap<T, TFill>> {
    /**
     * Constructor of {@link ZipLongest}.
     */
    constructor(iterables: ToIterables<T>, fillValue: TFill);
    /**
     * First iterable.
     */
    readonly iterables: ToIterables<T>;
    /**
     * The value that is used as placeholders
     * for early-stopped iterables.
     */
    readonly fillValue: TFill;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<MixinMap<T, TFill>>;
}
```
