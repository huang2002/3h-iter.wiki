# filter

```ts
type FilterPredictor<T> = (value: T, index: number) => boolean;

/**
 * Get a new iterable object that filters the given one
 * according to corresponding return value of the predictor
 * @example
 * ```js
 * [...Iter.filter([0, 1, 2], x => x > 0)]
 * // -> [1, 2]
 * ```
 */const filter: <T>(iterable: Iterable<T>, predictor: FilterPredictor<T>) => Filter<T>;
class Filter<T> implements Iterable<T> {
    readonly iterable: Iterable<T>;
    readonly predictor: FilterPredictor<T>;
    constructor(iterable: Iterable<T>, predictor: FilterPredictor<T>);
    [Symbol.iterator](): Iterator<T>;
}
```
