# enumerate

```ts
/**
 * Get a new iterable that yields tuples of
 * indices and values from the given one.
 * @example
 * ```js
 * [...Iter.enumerate('ABC')]
 * // -> [[0, 'A'], [1, 'B'], [2, 'C']]
 * ```
 */
const enumerate: <T>(iterable: Iterable<T>) => Enumerate<T>;

/**
 * Type of result tuples from {@link Enumerate}.
 */
type EnumerateItem<T> = [index: number, value: T];

/**
 * An iterable that yields tuples of
 * indices and values from the given one.
 */
class Enumerate<T> implements Iterable<EnumerateItem<T>> {
    /**
     * Constructor of {@link Enumerate}.
     */
    constructor(iterable: Iterable<T>);
    /**
     * Original iterable.
     */
    readonly iterable: Iterable<T>;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<EnumerateItem<T>, undefined, undefined>;
}
```
