# every

```ts
/**
 * Type of predictors in {@link every}.
 */
type EveryPredictor<T> = (value: T, index: number) => boolean;

/**
 * Returns `true` when `predictor` returns `true`
 * for every value from the given iterable; returns `false` otherwise.
 */
const every: <T>(iterable: Iterable<T>, predictor: EveryPredictor<T>) => boolean;
```
