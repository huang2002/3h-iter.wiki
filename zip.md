# zip

```ts
/**
 * Create an iterable object that yields tuples of values from
 * the given iterable objects and stops when the shortest one stops.
 * @example
 * ```js
 * [...Iter.zip([0, 1, 2], 'abc')]
 * // -> [[0, 'a'], [1, 'b'], [2, 'c']]
 * ```
 */
const zip: <T extends readonly unknown[]>(...iterables: ToIterables<T>) => Zip<T>;

/**
 * An iterable object that yields tuples of values from
 * the given iterable objects and stops when the shortest one stops.
 */
class Zip<T extends readonly unknown[]> implements Iterable<T> {
    /**
     * Constructor of {@link Zip}.
     */
    constructor(...iterables: ToIterables<T>);
    /**
     * First iterable.
     */
    readonly iterables: ToIterables<T>;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<T>;
}
```
