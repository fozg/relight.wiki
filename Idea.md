
```js
const store = new Relight({
  count: 1,
  add: (dispatch, state) => {
    dispatch({count: state.count + 1})
  }
})

```
***
