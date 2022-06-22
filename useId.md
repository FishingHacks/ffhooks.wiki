# useId
`useId(id, genId?)` returns the id, if supplied. Otherwise it generates one using the genId function.

Typedef:
```ts
function useId(id: string|null|undefined, genId?: ()=>string): string;
```