# useToggle
`useToggle(initialValue, choices)` returns an Array that contains:
- The selected Value
- The Function to select the next Value

Typedef:
```ts
function useToggle<T>(initialValue: T, choices: <any extends Array<T>>): [T/* State */, ()=>void/* toggle */];
```