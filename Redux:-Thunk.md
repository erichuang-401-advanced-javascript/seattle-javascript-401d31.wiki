Thunk is another way of saying higher order functions or functions that return functions. The way it is structured can be used to "delay" a function:
```
sum = (a) => (b) => a + b;
let shouldBeThree = sum(1)(2); // 3

function num1(a) {
  return function num2(b) {
    return a + b;
  }
}
let shouldBeThree = num1(1)(2); // 3
```
Because the call stack is LIFO, functions will resolve the innermost calculations/functions first before it will moving "outwards". In this case sum() will not resolve until its function calling _b_ is resolved, which will only resolve when a + b is finished. Once a + b is done, _b_ resolves, then _a_. This segmentation can be used to control when a desired result will happen.
```

To put this in context with redux dispatches and async calls to the database, we first change our mapPropsToDispatch function to return functions, not direct dispatches:

----------------------------------------------------------------------------
 component.js
----------------------------------------------------------------------------
```
import createUser from '../actions/user-actions';

...

const mapPropsToDispatch = dispatch => {
  return {
    getUser: (data) => { dispatch( createUser(data) ) }
  }
}
```
By wrapping the dispatch in a function we are delaying the dispatch so that it doesn't go directly to the reducer before thunk intercepts it.
----------------------------------------------------------------------------
 user-actions.js
----------------------------------------------------------------------------

```
createUser = (data) => {
  return (dispatch) => {
    // here is where an async add user request would go to database
    superagent.post(http://database-url/signup)
      .send(data)
      .then(response => {
        data.stuff = response.body;
        dispatch(action(CREATE_USER(data));
      });
  }
}
```
NOTE: need to applyMiddleware when createStore(reducer, applyMiddleware(thunk));