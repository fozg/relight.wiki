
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
const RootStore = new Relight({
  countStore: CountStore
})
```
***
```js
const RootStore = new Relight({
  globalCount: 1,
  countStore: CountStore,
  otherStore: OtherStore,
  globalAction: (dispatch, state) => {
    // change other store
    dispatch({countStore: state.countStore.count})
  },
  updateGlobalCount() => {
    dispatch({globalCount: state.globalCount})
  }
})
```