# zip

```ts
/**
 * Create an iterable object that yields pairs of values from
 * the given two iterable objects (stops when the shorter one stops)
 * @example
 * ```js
 * [...Iter.zip([0, 1, 2], 'abc')]
 * // -> [[0, 'a'], [1, 'b'], [2, 'c']]
 * ```
 */const zip: <T, U>(a: Iterable<T>, b: Iterable<U>) => Zip<T, U>;
class Zip<T, U> implements Iterable<readonly [T, U]> {
    readonly a: Iterable<T>;
    readonly b: Iterable<U>;
    constructor(a: Iterable<T>, b: Iterable<U>);
    [Symbol.iterator](): Iterator<readonly [T, U]>;
}
```
