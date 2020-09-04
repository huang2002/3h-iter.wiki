# reduce

```ts
type Reducer<T, U> = (data: T) => U;const reduce: <T, U>(iterable: Iterable<T>, reducer: Reducer<T, U>) => Reduce<T, U>;class Reduce<T, U> implements Iterable<U> {
    readonly iterable: Iterable<T>;
    readonly reduce: Reducer<T, U>;
    constructor(iterable: Iterable<T>, reduce: Reducer<T, U>);
    [Symbol.iterator](): {
        next(): IteratorReturnResult<any> | {
            value: U;
        };
    };
}
```
