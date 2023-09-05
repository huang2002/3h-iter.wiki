# zip

```ts
/**
 * Create an iterable object that yields pairs of values from
 * the given iterable objects and stops when the shortest one stops.
 * @example
 * ```js
 * [...Iter.zip([0, 1, 2], 'abc')]
 * // -> [[0, 'a'], [1, 'b'], [2, 'c']]
 * ```
 */
const zip: <T, U>(iterableA: Iterable<T>, iterableB: Iterable<U>) => Zip<T, U>;

/**
 * An iterable object that yields pairs of values from
 * the given iterable objects and stops when the shortest one stops.
 */
class Zip<T, U> implements Iterable<readonly [T, U]> {
    /**
     * Constructor of {@link Zip}.
     */
    constructor(iterableA: Iterable<T>, iterableB: Iterable<U>);
    /**
     * First iterable.
     */
    readonly iterableA: Iterable<T>;
    /**
     * Second iterable.
     */
    readonly iterableB: Iterable<U>;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<readonly [T, U]>;
}
```
