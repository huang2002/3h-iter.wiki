# filter

```ts
/**
 * Type of filter predictors.
 */
type FilterPredictor<T> = (value: T, index: number) => boolean;

/**
 * Get a new iterable object that filters the given one
 * according to corresponding return values of the predictor.
 * @example
 * ```js
 * [...Iter.filter([0, 1, 2], (x) => (x > 0))]
 * // -> [1, 2]
 * ```
 */
const filter: <T>(iterable: Iterable<T>, predictor: FilterPredictor<T>) => Filter<T>;

/**
 * An iterable object that filters the given one
 * according to corresponding return values of the predictor.
 */
class Filter<T> implements Iterable<T> {
    /**
     * Constructor of {@link Filter}.
     */
    constructor(iterable: Iterable<T>, predictor: FilterPredictor<T>);
    /**
     * Original iterable.
     */
    readonly iterable: Iterable<T>;
    /**
     * Predictor.
     */
    readonly predictor: FilterPredictor<T>;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<T, undefined, undefined>;
}
```
