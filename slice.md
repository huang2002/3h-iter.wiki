# slice

```ts
/**
 * Similar to `Array.prototype.slice`,
 * but operates on iterable objects
 * @example
 * ```js
 * const range = Iter.range(0, 10)
 * [...Iter.slice(range, 1, 4)]
 * // -> [1, 2, 3]
 * ```
 */const slice: <T>(iterable: Iterable<T>, start?: number, stop?: number) => Slice<T>;
class Slice<T> implements Iterable<T> {
    readonly iterable: Iterable<T>;
    readonly start: number;
    readonly stop: number;
    constructor(iterable: Iterable<T>, start?: number, stop?: number);
    [Symbol.iterator](): Iterator<T>;
}
```
