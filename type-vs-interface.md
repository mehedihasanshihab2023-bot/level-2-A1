# Type Aliases vs Interfaces in TypeScript

TypeScript gives us two ways to describe the shape of an object: `type` aliases and `interface` declarations. Most of the time they look interchangeable, so beginners often wonder which one to pick. The real differences show up in edge cases, not in daily usage.

Both syntaxes can describe an object with properties, and both support generics, so a function typed with either behaves identically.

```ts
type User = { id: number; name: string };

interface Account {
  id: number;
  name: string;
}
```

The first major difference is declaration merging. Two interfaces with the same name merge into one, which is useful when you extend a library type. A type alias cannot be reopened; declaring it twice is an error.

The second difference is expressiveness. A `type` alias can name anything: unions, intersections, primitives, tuples, and conditional types. An interface can only describe object shapes, but it can `extends` many interfaces at once.

```ts
type Status = "idle" | "loading" | "done";
type Coordinates = readonly [number, number];

interface Admin extends Account {
  permissions: string[];
}
```

A common convention is to use `interface` for public object contracts and class implementations, and `type` for unions, tuples, mapped types, and utility compositions. Performance is rarely a factor at typical project sizes.

## Conclusion

Choose `interface` when you want extensibility, declaration merging, or a clear contract for objects. Choose `type` when you need unions, tuples, or computed types. Being consistent within a codebase matters more than the choice itself.
