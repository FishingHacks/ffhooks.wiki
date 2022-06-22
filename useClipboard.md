# useClipboard
`useClipboard(timeout)` returns an array, that contains if the value is copied (resets after timeout), and a function to copy text

Typedef:
```ts
function useClipboard(timeout: number): [bool, (text: string)=>Promise<void>];
```