# range

```ts
type RangeFactory = ((stop: number) => Range) | ((start: number, stop: number, step?: number) => Range);

/**
 * Create an iterable object that iterates the specific range
 * @example
 * ```js
 * [...Iter.range(5)] // -> [0, 1, 2, 3, 4]
 * [...Iter.range(1, 4)] // -> [1, 2, 3]
 * [...Iter.range(0, .5, .2)] // -> [0, .2, .4]
 * ```
 */const range: RangeFactory;
class Range implements Iterable<number> {
    constructor(stop: number);
    constructor(start: number, stop: number, step?: number);
    readonly start: number;
    readonly stop: number;
    readonly step: number;
    [Symbol.iterator](): Iterator<number>;
}{};
```
