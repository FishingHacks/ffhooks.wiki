# useQueue
`useQueue(initialValue, size)` returns a value, that can hold sizes amount of elements, everything over that will get into the queue.
It returns an Object containing:
- The State (.state)
- The Queue (.queue)
- A Function to add Elements (.add)
- A Function to update Elements, when supplied with a function it will call it with the state and queue merged (.update)
- A Function to remove the first Element (.removeFirst)
- A Function to clean the Queue

Typedef:
```ts
function useQueue<T>(initialValue: <any extends Array<T>>, size: number): Queue

interface Queue{state: Array<T>, queue: Array<T>, add: (T)=>void, update: (Array<T>|(values: Array<T>)=><any extends Array<T>>)=>void, removeFirst: ()=>void, cleanQueue: ()=>void}
```