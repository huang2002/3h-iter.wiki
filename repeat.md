# repeat

```ts
/**
 * Create a new iterable object that repeats
 * the given one specific times.
 */
const repeat: <T>(iterable: Iterable<T>, count: number) => Repeat<T>;

/**
 * An iterable object that repeats
 * the given one specific times.
 */
class Repeat<T> implements Iterable<T> {
    /**
     * Constructor of {@link Repeat}.
     */
    constructor(iterable: Iterable<T>, count: number);
    /**
     * Original iterable.
     */
    readonly iterable: Iterable<T>;
    /**
     * Repeat count.
     */
    readonly count: number;
    /**
     * Iterator factory.
     */
    [Symbol.iterator](): Iterator<T, undefined, undefined>;
}
```
