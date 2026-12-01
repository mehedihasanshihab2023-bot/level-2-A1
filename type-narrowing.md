# Type Narrowing in TypeScript

Type narrowing is how TypeScript turns a broad type into a precise one inside a guarded block. When a value is a union, the compiler refuses to let you call methods that belong to only one member. A runtime check acts as proof, and the type is reduced for the rest of that branch.

`typeof` handles primitives. Each branch knows exactly which type it holds.

```ts
function describe(value: string | number | boolean): string {
  if (typeof value === "string") {
    return value.trim().toLowerCase();
  }
  if (typeof value === "number") {
    return value.toFixed(2);
  }
  return value ? "Active" : "Inactive";
}
```

`instanceof` narrows class instances, which is common with errors and DOM nodes.

```ts
function messageOf(error: unknown): string {
  if (error instanceof Error) {
    return error.message;
  }
  return "Unknown failure";
}
```

The `in` operator checks whether a property exists, so it separates object shapes that share no discriminative field.

```ts
type Dog = { bark: () => void };
type Fish = { swim: () => void };

function move(animal: Dog | Fish): void {
  if ("bark" in animal) {
    animal.bark();
  } else {
    animal.swim();
  }
}
```

Discriminated unions with a literal tag, custom type predicates (`value is T`), and truthiness checks are other everyday techniques. All of them rely on the same idea: prove the shape before you touch it.

## Conclusion

Narrowing keeps unsafe casts out of your code. Combine `typeof`, `instanceof`, and `in` with clear guards, and the compiler will verify every branch for you.
