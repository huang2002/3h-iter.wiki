# chain

```ts
/**
 * Create a new iterable object that concats the given ones
 * @example
 * ```js
 * [...Iter.chain([0, 1], [2, 3])]
 * // -> [0, 1, 2, 3]
 * ```
 */const chain: <T>(...iterables: Iterable<T>[]) => Chain<T>;
class Chain<T> implements Iterable<T> {
    constructor(...iterables: Iterable<T>[]);
    readonly iterables: Iterable<T>[];
    [Symbol.iterator](): Iterator<T>;
}
```
