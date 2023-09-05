# range

```ts
/**
 * Type of {@link range}.
 */
interface RangeFactory {
    (stop: number): Range;
    (start: number, stop: number, step?: number): Range;
}

/**
 * Create an iterable object that iterates the specific range.
 * @example
 * ```js
 * [...Iter.range(5)] // -> [0, 1, 2, 3, 4]
 * [...Iter.range(1, 4)] // -> [1, 2, 3]
 * [...Iter.range(0, .5, .2)] // -> [0, .2, .4]
 * ```
 */
const range: RangeFactory;

/**
 * An iterable object that iterates the specific range.
 */
class Range implements Iterable<number> {
    /**
     * Constructor of {@link Range}. \
     * Default step: `(stop > start) ? 1 : -1`.
     */
    constructor(stop: number);
    constructor(start: number, stop: number, step?: number);
    /**
     * The start of the range.
     */
    readonly start: number;
    /**
     * The stop of the range.
     */
    readonly stop: number;
    /**
     * The step of iteration.
     */
    readonly step: number;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<number, undefined, undefined>;
}
```
