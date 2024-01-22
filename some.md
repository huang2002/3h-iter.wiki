# some

```ts
/**
 * Type of predictors in {@link some}.
 */
type SomePredictor<T> = (value: T, index: number) => boolean;

/**
 * Returns `true` when `predictor` returns `true`
 * for any value from the given iterable; returns `false` otherwise.
 */
const some: <T>(iterable: Iterable<T>, predictor: SomePredictor<T>) => boolean;
```
