
https://user-images.githubusercontent.com/1496580/167520054-91817992-6d89-4dc9-9fe6-ccaa0ad8f9d2.mov

# BitAboutState is connected with Redux DevTools
> It allows you to fully control the state by DevTools and Flipper (on React Native)

It basically works out of the box and has the following features:
- [x] Multiple store instances, with different names (`useStoreName` hook)
- [x] Recording toggle
- [x] Dispatching external props changing action
- [x] Dispatching side-effect action (unexpected state change)
- [x] Dispatching setState actions
- [x] Jumping to past actions/states
- [x] Reseting state
- [x] Importing state
- [ ] ~~Rollback / Skip action~~ (probably will never be possible - the state it's not fully deterministic)
- [ ] ~~Reorder~~ (unsupported)
- [x] Commiting action from devTools

## Recording side-effects 
> Side effects are unexpected, often internal, state changes or refreshes. They can be triggered by ending some asynchronous job (API call) or catching some event (for example from `@bit-about/event`).

You can wrap your side-effects functions into the `useSideEffect`, to make the state change expected and followable in dev tools.
```jsx
const [StoreProvider, useStore] = state(() => {
  const [autoIncrementJohn, setAutoIncrementJohn] = useState(0)

  const incrementJohn = useSideEffect(
    () => setAutoIncrementJohn((value) => value + 1),
    'autoIncrementJohn'
  )

  useEffect(() => {
    const interval = setInterval(incrementJohn, 5000)
    return () => clearInterval(interval)
  }, [incrementJohn])

  return {
    autoIncrementJohn
  }
})
```

<img width="635" alt="image" src="https://user-images.githubusercontent.com/1496580/167520926-4ac570c3-617c-4be4-983f-91eea7d3ebbc.png">

## Giving a name to store
> When you have many stores you can give them a name using `useStoreName` hook.
```jsx
const [StoreProvider, useStore] = state(() => {
  useStoreName('MyCustomStore')

  const [alice, setAlice] = useState(0)

  return {
    alice,
    setAlice
  }
})
```

which is resulting in:

<img width="373" alt="image" src="https://user-images.githubusercontent.com/1496580/167521356-f97aed38-9660-4f06-951d-542b05d13db2.png">

## Interloping with @bit-about/event
> Listeners in @bit-about/event are basically plain side-effects, so you can wrap them in `useSideEffect` as well

```jsx
const [StoreProvider, useStore] = state(() => {
  const [isLightOn, setIsLightOn] = useState(false)

  useEvent({
    lightSwitchPressed: useSideEffect(() => setIsLightOn(value => !value), 'toggleLight')
  })

  return {
    isLightOn
  }
})
```
