# zipLongest

```ts
/**
 * Similar to `zip`, but continues yield value pairs after
 * the shorter iterable object stops and uses `fillValue`
 * as placeholders
 * @example
 * ```js
 * [...Iter.zipLongest([0, 1, 2], 'ab', '-')]
 * // -> [[0, 'a'], [1, 'b'], [2, '-']]
 * ```
 */const zipLongest: <T>(a: Iterable<T>, b: Iterable<T>, fillValue: T) => ZipLongest<T>;
class ZipLongest<T> implements Iterable<readonly [T, T]> {
    readonly a: Iterable<T>;
    readonly b: Iterable<T>;
    readonly fillValue: T;
    constructor(a: Iterable<T>, b: Iterable<T>, fillValue: T);
    [Symbol.iterator](): Iterator<readonly [T, T]>;
}
```
