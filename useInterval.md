# useInterval
`useInterval(func, ms)` returns an Array containing:
- The boolean wheather or not the Interval is paused
- A Function to toggle the Interval
- A Function to pause the Interval
- A Function to start the Interval

Typedef:
```ts
function useInterval(()=>void, ms: number): [boolean, ()=>void, ()=>void, ()=>void];
```