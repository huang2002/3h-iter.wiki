# common

```ts
/**
 * Map the given type to contain iterables.
 */
type ToIterables<T extends {}> = {
    [K in keyof T]: Iterable<T[K]>;
};

/**
 * Mix type `U` into the values of type `T`.
 */
type MixinMap<T extends {}, U> = {
    [K in keyof T]: T[K] | U;
};
```
