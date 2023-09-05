# map

```ts
/**
 * Type of map functions.
 */
type Mapper<T, U> = (data: T, index: number) => U;

/**
 * Create a new iterable object that maps the given one
 * using provided map function.
 * @example
 * ```js
 * [...Iter.map([0, 1, 2], (x) => (x * 2))]
 * // -> [0, 2, 4]
 * ```
 */
const map: <T, U>(iterable: Iterable<T>, mapper: Mapper<T, U>) => Map<T, U>;

/**
 * An iterable object that maps the given one
 * using provided map function.
 */
class Map<T, U> implements Iterable<U> {
    /**
     * Constructor of {@link Map}.
     */
    constructor(iterable: Iterable<T>, mapper: Mapper<T, U>);
    /**
     * Original iterable.
     */
    readonly iterable: Iterable<T>;
    /**
     * Map function.
     */
    readonly mapper: Mapper<T, U>;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<U, undefined, undefined>;
}
```
