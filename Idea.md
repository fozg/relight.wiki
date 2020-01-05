
```js
const CountStore = new Relight({
  count: 1,
  add: (dispatch, state) => {
    dispatch({count: state.count + 1})
  }
})

```
***
```js
const RootStore = new LightState({
  countStore: CountStore
})
```