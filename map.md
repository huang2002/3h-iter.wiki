# map

```ts
type Mapper<T, U> = (data: T, index: number) => U;

/**
 * Create a new iterable object that maps the given one
 * using provided mapper
 * @example
 * ```js
 * [...Iter.map([0, 1, 2], x => x * 2)]
 * // -> [0, 2, 4]
 * ```
 */const map: <T, U>(iterable: Iterable<T>, mapper: Mapper<T, U>) => Map<T, U>;
class Map<T, U> implements Iterable<U> {
    readonly iterable: Iterable<T>;
    readonly mapper: Mapper<T, U>;
    constructor(iterable: Iterable<T>, mapper: Mapper<T, U>);
    [Symbol.iterator](): Iterator<U>;
}
```
