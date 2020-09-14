# repeat

```ts
/**
 * Create a new iterable object that repeats
 * the given one specific times
 */const repeat: <T>(iterable: Iterable<T>, count: number) => Repeat<T>;
class Repeat<T> implements Iterable<T> {
    readonly iterable: Iterable<T>;
    readonly count: number;
    constructor(iterable: Iterable<T>, count: number);
    [Symbol.iterator](): Iterator<T>;
}
```
