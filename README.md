# Problem Solving with TypeScript & OOP

This repository contains my submission for the **Problem Solving with TypeScript & OOP** assignment. It covers core TypeScript concepts from Modules 1–3: basic types, optional parameters, readonly tuples, interfaces, type narrowing, generics, Promises, and object-oriented programming.

## Repository Contents

| File | Description |
| --- | --- |
| [`solutions.ts`](./solutions.ts) | All eight coding solutions in a single TypeScript file |
| [`type-vs-interface.md`](./type-vs-interface.md) | Blog 1 — Type aliases vs interfaces in TypeScript |
| [`type-narrowing.md`](./type-narrowing.md) | Blog 2 — Type narrowing with `typeof`, `instanceof`, and `in` |

## Solutions Overview

1. **`multiplyValue`** — Multiplies a value by an optional multiplier, defaulting to `2` while respecting `0`.
2. **`processInput`** — Handles `string | number | boolean` input using `typeof` narrowing.
3. **`formatCoordinate`** — Formats a `readonly [number, number, string]` tuple into a location string.
4. **`concatenateArrays`** — Generic rest-parameter function that merges arrays of the same type.
5. **`Course` / `getPopularCourses`** — Interface plus a non-mutating filter for published courses.
6. **`pluckValues`** — Generic property picker constrained with `K extends keyof T`.
7. **`Employee` / `Manager`** — Class inheritance using `protected` and `private` access modifiers.
8. **`validateAgeAsync`** — Promise-based age check that resolves after one second or rejects with an `Error`.

## Blog Posts

- [Type Aliases vs Interfaces in TypeScript](./type-vs-interface.md)
- [Type Narrowing in TypeScript](./type-narrowing.md)

## Running the Code

```bash
npx tsc solutions.ts --strict --noEmit
```

Every function and method declares explicit parameter and return types, and the file contains no console output so the exported logic can be tested directly.
